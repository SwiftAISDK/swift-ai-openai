# Changelog

## 1.6.0

- Adds outputFileExpiresAfter for batch output and error files and preserves file IDs on status and list results. OpenAI Responses accepts completion SSE events up to 512 MiB. Realtime transcription adds Whisper and both non-diarized GPT-4o transcription models. The model-specific effort catalog aligns reasoning, sampling and service tier policy with this upstream release. Reviewed npm @ai-sdk/openai 4.0.122 to 4.0.125. Offline validation passed with 56 owning packages, 3839 reported owning tests, 1761 compatibility tests and 55 tooling tests. The source audit records matching-release changes and retained coverage gaps. Paid provider calls were skipped.
  Compatibility: Existing selectors remain available. Chat Completions rejects function tools for models that require disabling reasoning and have no none effort. Use Responses for these combinations. Output retention is optional. The new SSE overload requires the Core release for this pass. The Swift capability value adds Sendable conformance.
