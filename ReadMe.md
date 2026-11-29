# Hill cipher learning suite

A Python/Tkinter educational Hill-cipher suite with text, image and WAV/Morse demonstrations.

**Status:** Learning repository. Source reviewed on 29 November 2026 at `8ed7820bad3d`. This status does not imply production readiness.

[Architecture](docs/architecture.md) · [Development log](docs/development-log.md) · [Design decisions](docs/design-decisions.md) · [Security](docs/security.md) · [Earlier project reference](docs/project-reference.md)

## What is implemented

| Location | Responsibility |
|---|---|
| [main.py](main.py) | Tkinter launcher |
| [hill/text_cipher.py](hill/text_cipher.py) | Text cipher interface and operations |
| [hill/image_cipher.py](hill/image_cipher.py) | Image transformation |
| [hill/audio_cipher.py](hill/audio_cipher.py) | Audio operations |
| [utils/matrix_utils.py](utils/matrix_utils.py) | Matrix helpers |
| [requirements.txt](requirements.txt) | Python dependencies |

**Stack:** Python, Tkinter, NumPy, SciPy, Pillow, imageio, matplotlib.

## Setup and run

Commands below start in the repository root unless an explicit directory change is shown.

Requires a desktop Python environment with Tkinter. Keep input files separate from generated outputs. The dependency file is unpinned.

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python main.py
```

## Verification

No automated tests were tracked on the inspected default branch. A meaningful manual check compares original and decoded data exactly, including odd dimensions and key invertibility.

Runtime tests were not rerun for this repository during the documentation audit. Commands and source paths were checked against the snapshot; environment-dependent behavior remains unverified.

## Known limitations

- The existing README says terminal menu and lists a GUI as future work, while main.py already launches Tkinter.
- The UI's 'maximum security' description is unsupported; present this as a classical-cipher exercise.
- Generated audio and bytecode are tracked. No modern security guarantee should be inferred.

## Proposed next step

Add exact round-trip and invalid-key tests; keep the scope educational.

## License

No project license file is present at the repository root in this snapshot. No new license has been selected; retain all existing third-party notices.
