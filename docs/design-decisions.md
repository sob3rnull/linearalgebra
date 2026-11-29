# Design decisions

## Evidence and interpretation

Observed design separates text, image and audio demonstrations around matrix transformations. Retrospective trade-off: a clear teaching example, with substantially different requirements from a modern encryption product.

## Source anchors

- [main.py](../main.py) — Tkinter launcher.
- [hill/text_cipher.py](../hill/text_cipher.py) — Text cipher interface and operations.
- [hill/image_cipher.py](../hill/image_cipher.py) — Image transformation.
- [hill/audio_cipher.py](../hill/audio_cipher.py) — Audio operations.
- [utils/matrix_utils.py](../utils/matrix_utils.py) — Matrix helpers.
- [requirements.txt](../requirements.txt) — Python dependencies.

## Trade-offs visible in the implementation

- The existing README says terminal menu and lists a GUI as future work, while main.py already launches Tkinter.
- The UI's 'maximum security' description is unsupported; present this as a classical-cipher exercise.
- Generated audio and bytecode are tracked. No modern security guarantee should be inferred.

## Proposed improvement

Add exact round-trip and invalid-key tests; keep the scope educational.

This proposal is retrospective reviewer analysis, not an accepted roadmap or an implemented feature. No record proving a comparison with unspecified alternative technologies was found in the reviewed material. Existing project guides remain the source for any explicitly documented original rationale.
