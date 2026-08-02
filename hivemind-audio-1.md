# Audio Binary Transport Specification

**Spec ID:** HIVEMIND-AUDIO-1 · **Version:** 1 · **Status:** Draft

This document defines how audio and related media travel as `BINARY`
messages: the default raw-audio format (§2), the two speech-to-text
request modes (§3), the text-to-speech return path (§4), the metadata
that accompanies a binary payload (§5), and where in the mesh audio
processing may be split (§6).

It refines **HIVEMIND-WIRE-1 §5**, which names the binary payload tags
this document gives meaning to, and **HIVEMIND-MSG-1 §3** (`BINARY`).
Servicing these payloads is part of the answering backend's remit
(**HIVEMIND-AGENT-1**), and a binary payload crosses the same admission
chain as any other (**HIVEMIND-POLICY-1**).

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- the **default raw-audio format** (§2) carried by `RAW_AUDIO` and the
  STT tags;
- the **STT request modes** (§3) — transcribe-only versus
  transcribe-and-handle;
- the **TTS return path** (§4);
- the **binary metadata** (§5) that parameterizes a payload;
- the **processing split** (§6) — where audio handling may live.

Servicing audio payloads is **optional**. Audio support is a separate
component that a deployment installs, and a core server ships without
it. A server that does not service audio payloads **MUST** ignore or
reject them, and everything in this specification then applies to it
vacuously. The conformance section (§7) binds only an implementation
that does service them.

This specification does **not** define:

- the **binary frame layout or payload-tag values** — those are
  **HIVEMIND-WIRE-1 §4–§5**;
- **wake-word, silence-gating, endpointing, STT, or TTS algorithms**
  — only the wire contract around them;
- the **non-audio binary tags** beyond their metadata: `FILE` and
  `NUMPY_IMAGE` are covered only by §5.

---

## 2. Default raw-audio format

A `RAW_AUDIO` payload (**HIVEMIND-WIRE-1 §5**), and the audio inside the
STT tags, carries **uncompressed PCM** samples. Unless overridden by
metadata (§5), the default format is:

| Parameter | Default |
|---|---|
| Encoding | signed 16-bit PCM, little-endian |
| Sample rate | 16000 Hz |
| Channels | 1 (mono) |

A sender **MAY** override sample rate and sample width via metadata
(§5); a receiver **MUST** honour the metadata values when present and
**MUST** fall back to the defaults above when they are absent. A
receiver that cannot process the stated format **MUST** reject the
payload rather than misinterpret the bytes — there is no in-band format
negotiation in a raw stream.

`RAW_AUDIO` is a **continuous stream**: a sender emits successive
`RAW_AUDIO` payloads as audio is captured. It is the satellite-streams,
server-processes case (§6). Which transport carries that stream is
deployment guidance, not a conformance rule. See §6.

Two distinct jobs are done on a raw stream, and this specification
keeps them apart by name:

- **Silence gating** — dropping the parts of the capture that carry no
  speech, so they never reach the wire. It saves bandwidth. It decides
  nothing about meaning.
- **Utterance endpointing** — deciding where one utterance begins and
  ends in the audio that did reach the wire. It is what an STT request
  is cut on.

For a `RAW_AUDIO` stream, **utterance endpointing is the server's
responsibility**: the server finds the boundaries inside the stream it
receives. This is the opposite of the STT tags (§3), where the
satellite has **already** endpointed and submits one complete utterance
per payload. A sender **MAY** apply silence gating locally, and it
usually does. Silence gating transfers no endpointing authority. On a
`RAW_AUDIO` stream the server still decides where an utterance ends.

---

## 3. STT request modes

A complete utterance submitted for speech-to-text uses one of two tags
(**HIVEMIND-WIRE-1 §5**), which differ in what happens **after**
transcription:

- **`STT_AUDIO_TRANSCRIBE`** — transcribe **only**. The server returns the
  transcript to the requesting peer and does **nothing further** with
  it. The response is a `BUS` message carrying the transcription result
  and its language.
- **`STT_AUDIO_HANDLE`** — transcribe **and act**. The server transcribes,
  then injects the resulting utterance into the answering backend as a
  Layer-1 message (**HIVEMIND-AGENT-1 §3**, **HIVEMIND-BRIDGE-1**), so
  it is handled as though spoken.

A single STT payload carries **one complete utterance**: the satellite
performs end-of-utterance detection locally and submits the finished
audio as one payload. There is **no** separate end-of-utterance
control message for an STT payload — payload boundary *is* utterance
boundary. (This differs from `RAW_AUDIO`, which is an open-ended
stream.)

If transcription yields nothing, the server **MUST** signal an unsuccessful
recognition to the peer rather than injecting an empty utterance.

---

## 4. TTS return path

A `TTS_AUDIO` payload carries **synthesized speech from server to
satellite** for playback. It **MUST** be accompanied by metadata (§5)
giving at least the spoken text and its language, so the receiver can
log, caption, or de-duplicate playback. The audio is a self-contained
clip (a complete encoded audio file), not a stream.

---

## 5. Binary metadata

Every `BINARY` message carries a metadata block (**HIVEMIND-WIRE-1
§4.1**) — a small set of key/value fields that parameterize the opaque
bytes. The fields a receiver relies on, by tag:

| Tag | Metadata fields |
|---|---|
| `RAW_AUDIO`, `STT_AUDIO_TRANSCRIBE`, `STT_AUDIO_HANDLE` | `sample_rate`, `sample_width`; `lang` for the STT tags |
| `TTS_AUDIO` | `lang`, `utterance` (the spoken text), `file_name` |
| `FILE` | `file_name` |
| `NUMPY_IMAGE` | `camera_id` |

A receiver **MUST** apply metadata where present and the §2 defaults
where an audio parameter is absent. A sender **MUST** include the
fields its tag requires for the receiver to act — an `STT` payload
without `lang` falls back to a deployment default, but a `FILE` without
`file_name` cannot be stored meaningfully and **SHOULD NOT** be sent.

Metadata is the **only** description of the bytes: the tag says *how to
handle*, the metadata says *with what parameters*, and the payload is
otherwise opaque (**HIVEMIND-WIRE-1 §5**).

---

## 6. Processing split (informative)

Audio handling can be divided between satellite and server in several
places. This section is **informative**: it explains which tag a given
split uses, not a normative requirement.

| Satellite does locally | Server does | Wire tag the satellite sends |
|---|---|---|
| Microphone, silence gating | Utterance endpointing, wake word, STT, TTS, backend | `RAW_AUDIO` (continuous, silence-gated stream) |
| Microphone, silence gating, wake word, utterance endpointing | STT, TTS, backend | `STT_AUDIO_HANDLE` (one utterance after wake) |
| Microphone, silence gating, wake word, utterance endpointing, STT, TTS | Backend only | `BUS` text utterance (no audio on the wire) |

The terms are the ones fixed in §2: silence gating drops non-speech
audio, utterance endpointing cuts the stream into utterances. Only the
second moves between the satellite and the server as the split
changes.

**Transport choice for a raw stream.** A `RAW_AUDIO` stream needs a
persistent, low-latency carrier. WebSocket
(**HIVEMIND-TRANSPORT-1 §3**) is the binding **RECOMMENDED** for it.
HTTP polling (§4 of that spec) and Usenet (§6 of that spec) trade
latency for reach and suit command and response, not a live stream. A
sender chooses its own transport and a receiver cannot see which
transport a payload crossed, so this is guidance for a deployment and
this specification states no conformance rule about it.

The lighter the satellite, the earlier in the pipeline it offloads, and
the more audio it streams. Which split a satellite implements determines
which tag it sends — a raw stream, a per-utterance STT payload, or
already-transcribed text on a `BUS` message.

---

## 7. Conformance

### An implementation that services audio `BINARY` payloads **MUST**:

- carry `RAW_AUDIO` and STT audio as PCM, honouring metadata
  `sample_rate`/`sample_width` and falling back to the §2 defaults when
  absent (§2, §5);
- reject a payload whose stated format it cannot process rather than
  misinterpret it (§2);
- treat an STT payload as exactly one complete utterance (§3);
- endpoint a `RAW_AUDIO` stream at the server, whether or not the
  sender applied silence gating (§2);
- for `STT_AUDIO_TRANSCRIBE`, return the transcript and take no further
  action; for `STT_AUDIO_HANDLE`, inject the utterance into the backend
  (§3);
- signal unsuccessful recognition rather than inject an empty utterance
  (§3);
- accompany `TTS_AUDIO` with at least `lang` and `utterance` metadata
  (§4, §5);
- include the metadata fields its tag requires (§5).

### An implementation that services audio `BINARY` payloads **MUST NOT**:

- treat the payload bytes as self-describing — the tag and metadata are
  the only description (§5).

---

## See also

- **HIVEMIND-WIRE-1** — the binary frame and the payload tags this
  document gives meaning to.
- **HIVEMIND-MSG-1** — the `BINARY` message type.
- **HIVEMIND-AGENT-1** — the backend that services injected utterances.
- **HIVEMIND-TRANSPORT-1** — why audio needs a persistent transport.
