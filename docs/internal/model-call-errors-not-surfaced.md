# Model-call failures are invisible in the agent UI

## Summary

When a model call fails and Temporal retries it, the agent UI shows nothing wrong.
Tool failures do show up (`tool_error`), so the two cases behave differently.
A user on a network that can't reach the model sees the agent stall with no
explanation, and every retry re-sends the request.

## What we saw

Session `agent-session-eee46ccb-f39c-4085-90ef-ff341ecd5b93` (`AutoModeTravelAgent`,
demo branch `demo/jev-weather-travel`, commit `2be7849`).

The laptop was on a wifi network with a captive portal (no real internet routing).

- First `gemini_interactions_create_streamed` activity scheduled 21:23:17,
  completed 21:32:12 on attempt 13: 12 failed attempts over about 9 minutes.
- Last recorded failure (`lastFailure` on the attempt-12 `ActivityTaskStarted` event):
  `sbx proxy: upstream request to generativelanguage.googleapis.com failed: tls: failed to
  verify certificate: x509: certificate is valid for wirelesssecure.venetianlasvegas.com,
  not generativelanguage.googleapis.com`.
  The portal answered with its own certificate and the sandbox proxy refused it.
- The activity retry policy is `initialInterval 1s`, `backoffCoefficient 2`,
  `maximumInterval 100s`, no `maximumAttempts`, and a 180s start-to-close timeout,
  so it retries until the network returns.
- The session's turn stream held 13 `model_interaction_started` / `model_interaction_ended`
  pairs and no error events. Each failed attempt looked like a model call that finished
  instantly with `usage: null`.

For contrast, an earlier session (`agent-session-eaac9005-...`) hit a flaky
`get_weather` tool (5 s `_HTTP_TIMEOUT` in `python/examples/react_agent/tool_activities.py`).
That showed 11 `tool_error` events in the UI, because tools publish one per failed attempt.
The workflow history showed no failures in either case, since activity retries don't add
history events.

## Cause

`python/temporal_agent_harness/ai_sdks/google_genai_plugin/_interactions_activity.py`:

- It publishes `ModelInteractionStarted`, then runs the stream.
- `ModelInteractionEnded(model=model, usage=usage)` is published in a `finally`, so it is
  sent on failure too, with `usage=None`.
- No event carries the error. `ToolErrorEvent` exists only for tools. The exception
  (translated by `translate_gemini_errors()`) goes to Temporal and nowhere else.

The pydantic_ai, openai_agents and typesafe harnesses publish the same started/ended pair
(`ai_sdks/*_harness.py`), so the gap is probably not specific to Gemini. Not checked.

## Impact

- Users can't tell "model call failing, retrying" from "model is thinking".
- The cause (here, a TLS error from a captive portal) is visible only in the Temporal UI's
  pending-activity "last failure" while retrying.
- Each retry re-sends the full request, so cost can accrue while nothing is shown.

## Ideas for a fix (not decided)

1. On failure, publish an error event for the model call carrying the attempt number and
   message, for example "model call failed, retrying (attempt 5): <message>". Options:
   add a field to `ModelInteractionEnded`, or a new event type, plus UI handling.
   Needs `activity.info().attempt` and care that the message doesn't leak secrets.
2. Cap or slow the retries, or show a "waiting for network" state after N attempts.
3. Consider the same for the other harnesses.

## Open questions

- Should the error be a new event type or part of `ModelInteractionEnded`?
- Should the UI treat attempts that error differently from completed model calls?
- Is unlimited retry on the model activity intended?
