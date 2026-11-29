# Architecture

Reviewed 29 November 2026 at `8ed7820bad3d`.

A Python/Tkinter educational Hill-cipher suite with text, image and WAV/Morse demonstrations.

## Component and data flow

```mermaid
flowchart LR
  U["Tkinter launcher"] --> T["Text module"]
  U --> I["Image module"]
  U --> A["Audio module"]
  T --> M["Matrix helpers"]
  I --> F["Output files"]
  A --> F
```

- [main.py](../main.py) — Tkinter launcher.
- [hill/text_cipher.py](../hill/text_cipher.py) — Text cipher interface and operations.
- [hill/image_cipher.py](../hill/image_cipher.py) — Image transformation.
- [hill/audio_cipher.py](../hill/audio_cipher.py) — Audio operations.
- [utils/matrix_utils.py](../utils/matrix_utils.py) — Matrix helpers.
- [requirements.txt](../requirements.txt) — Python dependencies.

## Runtime and dependencies

Python, Tkinter, NumPy, SciPy, Pillow, imageio, matplotlib.

Requires a desktop Python environment with Tkinter. Keep input files separate from generated outputs. The dependency file is unpinned.

## Boundaries and limitations

- The existing README says terminal menu and lists a GUI as future work, while main.py already launches Tkinter.
- The UI's 'maximum security' description is unsupported; present this as a classical-cipher exercise.
- Generated audio and bytecode are tracked. No modern security guarantee should be inferred.

See [security](security.md) for trust boundaries and [design decisions](design-decisions.md) for trade-offs.
