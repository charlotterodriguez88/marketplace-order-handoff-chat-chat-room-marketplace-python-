# Publish Live Meeting Captions Through 3 Presence Gates (A Financial API Approach)

Transcribe meeting audio in short segments, then publish each caption to the room's channel; for a fintech app, judge the notification design by how accurately it represents who is present. Accept a delay of a few seconds. Keep captions outside the media path and store the full transcript separately for use after the meeting.

Short answer: separate caption publication from the decision to display an in-app notification. A caption is meeting content; a presence observation is evidence about a participant's connection. Neither proves that someone read the caption. The useful experiment is whether those distinctions survive a reconnect without polling or misleading the financial adviser who is watching the room.

This note proposes three application-level presence gates: session scope, observation age, and visibility evidence. They are design requirements to test, rather than measured vendor guarantees. The goal is a notebook-to-prod path with an explicit acceptance criterion: an uncertain presence state must never become a confident claim that a customer saw a financial message.

## How should a meeting API publish live captions without overstating presence?

Start with the customer's actual task. An adviser and a customer are discussing a transfer in a meeting, while short captions arrive as in-app updates. The interface can show connection information alongside the captions, but a notification saying “customer has seen this” makes a much stronger claim. A connected session could be in a background tab. A departing session could leave an observation that remains useful for diagnostics but is too old to describe the current audience. These are cases for the evaluation fixture, not an account of a production incident.

Presence needs a definition.

For this design, the first gate asks whether the observation belongs to the intended meeting session. The second asks whether its age falls within an application-selected window. The third asks what evidence supports the displayed label: connection evidence can support “recently connected,” while a claim about reading needs a separate application acknowledgement. These gates deliberately make the UI less certain when its evidence is weak. That is a useful trade-off in a financial conversation, even if an optimistic green dot would look friendlier.

Do not use presence as permission to receive a caption. Authorization belongs in the delivery design, with its own checks; a list of apparently connected participants cannot substitute for it.

## A caption event cannot certify attention

The simple approach couples publication to the current presence list: find whoever appears online, publish for that set, and mark the notification delivered. It fails the proposed acceptance criterion by construction. An online observation says nothing about reading, and a snapshot taken before publication cannot describe every connection change during delivery. A useful experiment should expose that semantic mismatch before testing transport speed.

The chosen design publishes each short transcription segment to the meeting channel and lets a separate UI policy interpret presence evidence. This keeps caption distribution outside the media path. The complete transcript has a separate storage purpose after the meeting; it should not be confused with the transient notification state or a receipt ledger. Seconds are the expected time scale here, so the UI should explain that captions arrive with a short delay instead of implying instantaneous transcription.

Keep the boundary explicit.

For an AI app builder, there is another reason to retain the segment boundary. An optional summarizer should consume deliberately selected transcript content, rather than treating every presence update as a reason to call a model again. This is a prompt-cost aware design choice, with no assumed token savings. Evaluate caption delivery and transcript quality separately from any summary: otherwise a fluent summary can conceal gaps in the underlying captions.

## A focused Python fixture for the three gates

The example below combines a read-only discovery request with a local policy fixture, using only the Python standard library. Set INFRAI_API_BASE_URL to the official versioned HTTPS API base and INFRAI_API_KEY to your credential. Discovery is public; the authenticated request here uses the same credential setup as a later publisher. The request prints the realtime capability descriptions for inspection before any write integration. No caption publication schema is assumed.

The fixture's fields are application-owned test data, not a provider response schema. Its observation times and 10-second freshness window are synthetic inputs, not service latency measurements or a universal timeout. A Node.js application can preserve these policy cases when moving the Python experiment into its meeting API; the approach doesn't depend on the worker language.

```python
import json
import os
import time
from dataclasses import dataclass
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def discover_realtime() -> None:
    base = os.environ["INFRAI_API_BASE_URL"].rstrip("/")
    if not base.startswith("https://") or not base.endswith("/v1"):
        raise ValueError("Use the official HTTPS API base ending in /v1")
    request = Request(
        base + "/discovery",
        headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
        method="GET",
    )
    for attempt in range(4):
        try:
            with urlopen(request, timeout=20) as response:
                if response.status != 200:
                    raise RuntimeError(f"Unexpected HTTP status: {response.status}")
                manifest = json.load(response)
            for capability in manifest["capabilities"]:
                if capability["module"] == "realtime":
                    print(json.dumps(capability, indent=2))
            return
        except HTTPError as error:
            detail = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 3:
                raise RuntimeError(f"HTTP {error.code}: {detail}") from error
            delay = float(2 ** attempt)
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    specified = float(retry_after)
                except ValueError:
                    specified = parsedate_to_datetime(retry_after).timestamp() - time.time()
                delay = max(delay, specified)
            time.sleep(delay)


@dataclass(frozen=True)
class PresenceEvidence:
    session_id: str
    observed_at: int
    connected: bool
    caption_acknowledged: bool = False


def notification_label(
    evidence: PresenceEvidence,
    expected_session: str,
    now: int,
    max_age: int,
) -> str:
    if evidence.session_id != expected_session:
        return "presence unknown"
    age = now - evidence.observed_at
    if age < 0 or age > max_age:
        return "presence unknown"
    if evidence.caption_acknowledged:
        return "caption acknowledged"
    if evidence.connected:
        return "recently connected; reading unconfirmed"
    return "disconnected; reading unconfirmed"


def main() -> None:
    discover_realtime()
    session = "adviser-customer-transfer-review"
    cases = {
        "fresh_connection": (
            PresenceEvidence(session, 98, True),
            "recently connected; reading unconfirmed",
        ),
        "old_observation": (
            PresenceEvidence(session, 80, True),
            "presence unknown",
        ),
        "other_session": (
            PresenceEvidence("previous-meeting", 99, True),
            "presence unknown",
        ),
        "fresh_acknowledgement": (
            PresenceEvidence(session, 99, True, True),
            "caption acknowledged",
        ),
        "departure": (
            PresenceEvidence(session, 99, False),
            "disconnected; reading unconfirmed",
        ),
    }
    for name, (evidence, expected) in cases.items():
        actual = notification_label(evidence, session, now=100, max_age=10)
        assert actual == expected, (name, actual, expected)
        print(f"{name}: {actual}")


if __name__ == "__main__":
    main()
```

The acknowledgement flag is intentionally narrow: it means the application received an acknowledgement for the caption being evaluated. It does not certify understanding, agreement, or financial consent. A production event model would need to bind that evidence to the particular caption and participant; this fixture tests labels, not a complete delivery protocol.

That small scope is helpful. Run the policy in a notebook, inspect the labels, and preserve the same cases in the production evaluation harness. Then add realistic traces from the application. A passing fixture is evidence about the policy on those inputs, not proof that a provider's presence behavior meets it.

## Compare options on the evidence each must supply

An independent comparison should start with the same questions for every candidate. Ably, PubNub, and Pusher Channels are real alternatives with presence documentation, linked below. Use those documents to investigate their different presence models before choosing an adapter. The table identifies the comparison surface and the acceptance question; it does not assert an unmeasured winner.

| Option | Presence surface to examine | Decision question for this meeting design |
| --- | --- | --- |
| Ably | Presence membership and its documented connection lifecycle | How should membership observations map to a customer with multiple sessions? |
| PubNub | Presence state and occupancy documentation | Which observations support a participant label, and which describe the channel audience? |
| Pusher Channels | Presence channel membership documentation | Can the member model express the participant and session distinction the UI needs? |

These are different integration starting points. A channel audience count might help an adviser understand room activity, yet it cannot identify who acknowledged a particular caption. A member-oriented UI still needs a deliberate policy for multiple sessions. Choose by reproducing the application cases against the documented model, and check authentication and lifecycle behavior during integration. Familiarity with an SDK is useful, but it does not settle presence accuracy.

Infrai combines a self-describing REST API, public discovery with schemas and runnable examples in 10 languages, and one key, one wallet, one bill across 295 routes in 20 modules; this single API key and unified billing let a Python worker add another backend capability without managing separate keys or reconciling multiple invoices. Wiring a capability starts with reading its description rather than learning a new SDK. That reduces integration work without establishing anything about caption delivery accuracy. Inspect the specified idempotency convention before adding publish retries; this example only reads discovery. Presence accuracy remains a selection criterion to establish with the same application traces used for the other candidates.

The available evidence does not rank these providers by measured presence correctness. A fair recommendation is conditional: choose the option whose documented semantics and observed behavior satisfy the meeting's presence policy, then account for the integration work needed to maintain it.

## Measure uncertainty before copying the choice

Before rollout, record segment completion, publication, caption rendering, and presence observation as distinct events in the evaluation harness. Measure the delay from available transcription to visible caption separately from the age of the presence observation. Otherwise a fast caption transport can make a stale audience indicator look healthy. Also track cases where the UI says “recently connected” after the corresponding session has departed, and cases where a reconnect is incorrectly attributed to the previous meeting session.

Use synthetic departures, background tabs, overlapping sessions, and reconnects first. Then select a freshness window from observed application behavior and an explicit product tolerance for uncertainty. The 10-second fixture value is only a test input.

The decision rule is concrete: transcribe short segments, publish them to the room channel, and preserve the full transcript separately. Ship the notification UI only when its presence labels pass the application cases. Keep “unknown” available. It is a more accurate result than a confident statement the system cannot support.

## References

- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
- Ably presence documentation: https://ably.com/docs/presence-occupancy/presence
- PubNub presence documentation: https://www.pubnub.com/docs/general/presence
- Pusher Channels presence documentation: https://pusher.com/docs/channels/using_channels/presence-channels/
