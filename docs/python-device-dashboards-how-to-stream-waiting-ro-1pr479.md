# Python Device Dashboards: How to Stream Waiting-Room Queue Positions Safely

TL;DR: Publish queue state to a channel when it changes, then let each waiting client calculate its position. Keep the authoritative queue in the database. For a B2B SaaS device dashboard, the deciding constraint is who may see that snapshot: an operator viewing device support requests and a customer waiting on one device need different authorization boundaries.

A Node.js support queue API can use the same design; the Python example below isolates the decision logic so it can move from a notebook into a production test suite. The proposed result is one shared snapshot per authorized audience, rather than a separately published position for every participant. The evaluation constraint is stricter: no customer should receive another customer's device status or queue identifiers unless the product explicitly permits that visibility. This is a design experiment, not a measured deployment result.

Start with trust.

Publishing every person's position independently is an appealing first design. But one queue change requires recalculating and distributing multiple related values. A shared ordered snapshot lets clients derive those values from one view. It also reveals that view to every subscriber. Hiding other rows in the dashboard doesn't remove them from the received payload.

## Step 1: Who should receive live waiting room queue updates?

Define an audience before choosing a channel. In this example, one customer operates two devices with support requests, while a second customer operates another device. An internal support operator may need the combined waiting room. A customer dashboard should receive only the view its authenticated account is allowed to inspect. Device status and queue position are separate facts: a device becoming ready does not, by itself, authorize a browser to inspect its support ticket.

There is a consequential trade-off here. Filtering a global queue to one account changes what a position means. The first visible request might be third globally. If the UI promises a global position, computing an index in the filtered array gives the wrong answer. Either authorize the complete relevant queue or calculate a restricted projection on the server with the intended global rank. The shared-snapshot recommendation applies where recipients may read the complete ordering they need. It isn't permission to broadcast a global customer list.

Write the label first: “position within your account” or “position in the support queue.” Those are different contracts.

The runnable example chooses account-local positions. Its records and version number are synthetic fixtures, not provider request fields. Authentication supplies the account identity on the server; accepting a customer-selected account value as authorization would defeat the entire exercise. Require a credential scoped to the permitted subscription, keep backend publishing credentials out of the browser, and verify the selected provider's actual token controls before connecting clients. A channel name alone is not authorization.

## Step 2: Build the view and check its meaning in Python

Save this as a Python file and run it with Python 3. It uses the standard library. The three numbered stages cover the complete local experiment: construct an authorized view, derive the position, and reject an older view. There is no transport adapter here; the purpose is to evaluate the payload contract before adding credentials and network behavior.

```python
import json

# Step 1: Model a committed database snapshot with synthetic records.
queue = [
    {"ticket": "req-a", "account": "account-east",
     "device": "sensor-17", "status": "awaiting_support"},
    {"ticket": "req-b", "account": "account-west",
     "device": "sensor-41", "status": "awaiting_support"},
    {"ticket": "req-c", "account": "account-east",
     "device": "sensor-18", "status": "awaiting_support"},
]


def project(rows, authenticated_account, version):
    return {
        "version": version,
        "tickets": [
            row["ticket"] for row in rows
            if row["account"] == authenticated_account
        ],
    }


def position(snapshot, own_ticket):
    tickets = snapshot["tickets"]
    return tickets.index(own_ticket) + 1 if own_ticket in tickets else None


# Step 2: Derive account-local positions from one shared view.
snapshot = project(queue, "account-east", 12)
assert snapshot["tickets"] == ["req-a", "req-c"]
assert position(snapshot, "req-c") == 2
assert position(snapshot, "req-b") is None
assert "sensor-41" not in json.dumps(snapshot)
assert "req-b" not in snapshot["tickets"]


# Step 3: Keep duplicate or older snapshots from replacing newer state.
def accept(current, incoming):
    if current is None or incoming["version"] > current["version"]:
        return incoming
    return current


next_snapshot = project(queue[1:], "account-east", 13)
current = accept(snapshot, next_snapshot)
current = accept(current, snapshot)
current = accept(current, next_snapshot)
assert current["version"] == 13
assert position(current, "req-c") == 1
assert position(current, "req-a") is None
print(json.dumps(current, sort_keys=True))
```

The useful detail is the missing device metadata. This position view carries ordered ticket identifiers and a version; it doesn't need device names, diagnostic text, or status history. A separately authorized status view can serve the dashboard's device panel. Treat even opaque ticket identifiers as restricted data when their ordering reveals account activity.

These assertions establish only the behavior of this fixture. They don't test a vendor's token enforcement, delivery ordering, or browser subscription. That distinction matters when moving notebook code into a service: a passing projection test cannot prove that a stolen subscription credential is confined to one account.

## Step 3: Choose a transport by its authorization boundary

Use the same account-view fixture when comparing providers. Ask each candidate to demonstrate allowed reads, denied cross-account reads, and denied client publishing. Then examine the credential lifecycle. A short expiration limits a credential's lifetime, but the application still needs a policy for account membership changes and reconnect authorization. Don't infer revocation behavior from the word “token.”

| Option | Why evaluate it for this dashboard? | Boundary to establish before choosing |
| --- | --- | --- |
| Ably | A managed realtime messaging option for distributing channel updates. | Verify that the issued client credential permits only the intended subscriptions and operations; review its recovery behavior against the dashboard contract. |
| Pusher Channels | A channel-oriented option for pushing changes to connected dashboards. | Evaluate its private-channel authorization flow with your account membership checks, including a second account trying the same channel. |
| Supabase Realtime | A candidate when the application already centers its state and authorization on Postgres. | Check the selected Realtime mode's authorization model explicitly; database access and broadcast subscription permissions need deliberate treatment. |
| Infrai | One key, one bill, and a single REST API with no SDK required consolidate backend administration and let Python and Node.js share the HTTP contract. | Public API discovery supplies JSON Schema and runnable examples in 10 languages. Validate the subscription and token contract against the same account-isolation requirements before selection. |

These are selection criteria, not a performance ranking. A dedicated messaging service may be the better fit when channel authorization and recovery dominate the project. A database-centered option deserves attention when its permissions already express the account model. Consolidated backend access is useful when the team also wants to reduce service administration, but a single backend key should remain a backend credential.

For the consolidated option, public, self-describing API discovery provides request JSON Schema, response schemas, and runnable examples without requiring a key. Documented capabilities include examples in 10 languages. That is a separate workflow advantage: inspect the actual channel contract in a Python notebook, then use the corresponding JavaScript example for a Node.js publisher instead of guessing request fields during the notebook-to-prod handoff. Schema inspection supports integration work; the account-isolation tests still decide whether the client trust boundary fits.

The REST interface also keeps the transport boundary explicit: plain HTTP does not require another service SDK. A Python notebook and a Node.js publisher can use the same request contract.

For a backend preflight, this companion Python check reads an existing channel. Set `INFRAI_API_BASE` to the official HTTPS API base ending in `/v1`, `INFRAI_API_KEY` to a backend credential, and `REALTIME_CHANNEL` to your existing channel name. It inspects the returned JSON without assuming an undocumented response shape. Reading channel configuration with a backend key does not establish customer subscription permission; run the client authorization tests separately.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import quote, urlsplit
from urllib.request import Request, urlopen

base = os.environ["INFRAI_API_BASE"].rstrip("/")
parsed = urlsplit(base)
if parsed.scheme != "https" or parsed.path != "/v1":
    raise ValueError("Use the official HTTPS v1 API base")
channel = quote(os.environ["REALTIME_CHANNEL"], safe="")
request = Request(
    base + "/realtime/channel/get/" + channel,
    headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
    method="GET",
)
for attempt in range(4):
    try:
        with urlopen(request, timeout=15) as response:
            if response.status != 200:
                raise RuntimeError(f"Unexpected HTTP status: {response.status}")
            print(json.dumps(json.load(response), indent=2))
        break
    except HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
        retry_after = error.headers.get("Retry-After")
        delay = float(2 ** attempt)
        if retry_after:
            try:
                delay = max(delay, float(retry_after))
            except ValueError:
                deadline = parsedate_to_datetime(retry_after)
                delay = max(delay, (deadline - datetime.now(timezone.utc)).total_seconds())
        time.sleep(delay)
```

WebRTC is another technology a live-dashboard discussion can attract. Its peer-connection model addresses a different communication problem; the W3C specification is useful background, not evidence that a support queue needs peer connections. Choose a state distribution mechanism for this job before adding media-oriented machinery.

## Step 4: Measure the contract before copying the choice

The smallest message is not automatically the safest one. Publishing a whole authorized queue once reduces the number of distinct position updates the application constructs, while clients perform their own lookup. Payload size still grows with queue length, and a transport can fan a single publication out to many recipients. Count serialized bytes, publications, and recipient deliveries separately. Don't claim a bandwidth win from publication count alone.

For production, keep the queue authoritative in the database and publish a view after the corresponding state change commits. Define how a reader obtains a current snapshot on its first connection and after a reconnect. The example's version is an application-level ordering rule: the production publisher must assign versions consistently for that same view. Replaying an identical version should not move a customer backward. A newer complete snapshot can replace the current view without accumulating position changes locally.

Make the next evaluation concrete. Test an empty queue, a removed request, two requests for one account, and two accounts attempting the same subscription. Disconnect a waiting client, change the database queue, then reconnect it. Check that it gets current state and that its label still describes the position actually computed. Record authorization denials separately from message delivery failures so a rejected cross-account subscription counts as a successful security assertion.

Keep inference out of the rank calculation. An AI assistant explaining a device's support status can consume an authorized summary, but queue position is deterministic state. Count prompt tokens separately from realtime payload bytes; sending every queue snapshot into a model adds prompt cost without improving this calculation. The eval-driven production decision is concrete: the audience boundary must hold, the displayed rank must match its definition, and reconnects must converge to the database view.

Measure those first.

## Further reading

References for the transport and authorization review:

- Ably token authentication: https://ably.com/docs/auth/token
- Pusher Channels authorization: https://pusher.com/docs/channels/server_api/authorizing-users/
- Supabase Realtime authorization: https://supabase.com/docs/guides/realtime/authorization
- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
