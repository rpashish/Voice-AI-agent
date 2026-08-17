# Skill: Voice Channel

Loaded by: Backend Agent (Voice Adapter implementation), AI Agent (latency/response shaping).

## Scope

Implements `04-system-architecture.md` Section 5 (Voice Architecture). The Voice Channel Adapter is its own deployable service (AD-002) for operational/scaling reasons — but it remains strictly a **channel adapter**. All conversational/business logic still runs through the same shared Agent Orchestrator as text. If you find yourself writing intent-detection, RAG, or tool-selection logic inside the Voice Adapter, that's a violation of Principle 1 — move it to the shared orchestrator.

## Streaming

- STT emits partial and final transcripts continuously — the orchestrator can act on partials for UX (e.g., early barge-in detection) but only final transcripts drive actual turn decisions.
- TTS begins synthesizing/streaming audio as soon as enough response text is available — never wait for the full response before starting playback.

## Barge-in (the hardest part — budget real engineering time)

- Voice Activity Detection runs continuously, including while TTS is playing.
- On detected customer speech during TTS playback: the Playback Controller halts TTS output **immediately**, and the new utterance routes to STT as the next turn's input.
- This coordination state (is TTS currently playing? has barge-in fired?) lives in its own real-time control state, separate from general conversational session memory — see `redis` skill's note on Voice Session Management being distinct from Conversation Session State.

## Silence Detection

- A configurable timeout (tenant-adjustable via `agent_configurations.policy_settings`) triggers a re-prompt on no input; repeated timeouts trigger escalation, not an indefinite loop of re-prompts.

## Call Transfer

- Warm transfer only — the call is never dropped and re-initiated. The context package (FEAT-036) is delivered to the receiving human queue via the authenticated Escalation API, **never over the voice/audio channel itself** (this is a security control, not just a UX one — see `security` skill).

## Session Management

- `voice_sessions.provider_session_ref` is the link to the telephony provider's own call ID — unique, checked at session-establishment time.
- The WebSocket media stream is scoped to exactly one `voice_session_id`; the stream URL itself is a short-lived, single-use credential (prevents a second party attaching to an in-progress call's media).

## Failure Handling

- STT/TTS/telephony provider failures never produce dead air — per the Failure Architecture table (`04-system-architecture.md` Section 9): STT failure → "didn't catch that" re-prompt; TTS failure → pre-recorded fallback message; repeated failure → escalate. A silent hang is always a bug, never an acceptable degraded state.

## Testing

- Barge-in tested under realistic timing (not just "call the interrupt function and assert TTS stopped" — actually simulate concurrent audio).
- Silence-timeout tested end-to-end, including the escalation-after-repeated-timeout path.
- Call-transfer tested for context-package accuracy and that the call itself survives the handoff.
