# JIBONMESH

### Emergency messages that can keep moving when the network cannot.

JIBONMESH is a prototype Android app for sharing emergency SOS messages in areas with unreliable internet. A message is saved on the phone, can be relayed to nearby phones, and can sync to a backend when a connection becomes available.

This repository contains the **Team 1 mobile app and AI training work**. The backend and dashboard belong to Team 2 and are not included here, so online sync requires a separately running, compatible backend.

## What it does

- **Create an SOS offline.** Save a message and its location locally in SQLite.
- **Relay nearby.** Use Google Nearby Connections to pass messages between phones, with duplicate checks and a configurable time-to-live (TTL).
- **Sync when connected.** Upload unsynced messages to the backend's `POST /api/sync` endpoint when internet access is available.
- **Use English or Bangla.** Change the app language in Settings.
- **Prepare AI models.** Train classical text classifiers for message category and urgency using the included starter dataset.

> JIBONMESH is a capstone prototype, not an emergency service. Do not rely on it as the sole way to contact responders.

## How a message travels

```mermaid
flowchart LR
    A[Create SOS] --> B[Save on phone]
    B --> C[Relay to nearby phones]
    C --> D{Internet available?}
    D -- Not yet --> C
    D -- Yes --> E[POST /api/sync]
    E --> F[Team 2 backend]
```

The backend is a separate integration; this repository provides the mobile client and AI model-training scripts.

## Get started

### Requirements

- Windows 11 (commands below use PowerShell)
- Flutter SDK and Android SDK (Android Studio can install the SDK)
- Python 3.11 or 3.12
- An Android 8.0+ phone with Bluetooth and location permissions, or an Android emulator

Check that `flutter`, `python`, and `py` are available in PowerShell. From the repository root, create the Android project and run the app:

```powershell
python mobile\tools\build_project.py
Set-Location mobile\app
flutter pub get
flutter doctor
flutter devices
flutter run
```

The Android project under `mobile\app` is generated locally and is not committed. If it already exists and you need to copy the current app source into it, run this from the repository root instead:

```powershell
python mobile\tools\build_project.py --skip-create
```

To build a release APK, run this from `mobile\app`:

```powershell
flutter build apk --release
```

The APK is written to `build\app\outputs\flutter-apk\app-release.apk`.

### Connect to a backend

Set the backend URL and API key in the app's Settings. The Android emulator can reach a service on the development computer at `http://10.0.2.2:8000`. For a physical phone, use the computer's reachable LAN address and ensure both devices can communicate.

The app's built-in API key is for local development only. Replace it with a securely managed value before connecting to any real or shared service; never put production credentials in source control.

## Train the AI models

From the repository root, create an environment and install the classical-training dependencies:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r ai\requirements-training.txt
```

Generate the starter data and train/evaluate category and urgency classifiers:

```powershell
python ai\generate_dataset.py
python ai\train_classical.py --models-out model_handoff
```

The scripts write model files and metadata to `model_handoff` and evaluation reports to `ai\reports`. These generated artifacts are ignored by Git; coordinate with Team 2 before handing off model files.

An optional BanglaBERT experiment is available for a GPU-enabled environment such as Google Colab:

```powershell
pip install -r ai\requirements.txt
python ai\train_transformer.py --task category
python ai\train_transformer.py --task urgency
```

The transformer script is experimental and has not been validated as part of the default app or backend flow.

## Dataset and limitations

The included 4,000-row dataset is **synthetic and template-based**. It is useful for exercising the training pipeline, but it does not represent real-world emergency language or establish real-world model accuracy. Expand and carefully review a representative, appropriately consented dataset before drawing conclusions about model performance.

Nearby discovery and background behavior vary across Android versions and devices. Test relay and sync behavior on physical phones, including when connectivity is interrupted. See [`docs/TEST_PLAN.md`](docs/TEST_PLAN.md) for the team's manual test checklist and [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the broader system design.

## Repository layout

| Path | Purpose |
| --- | --- |
| `mobile/lib/` | Flutter app screens, models, and services |
| `mobile/tools/build_project.py` | Generates the local Android project and applies app permissions |
| `ai/data/messages.csv` | Synthetic starter dataset |
| `ai/generate_dataset.py` | Dataset generator |
| `ai/train_classical.py` | Classical model comparison and evaluation |
| `ai/train_transformer.py` | Optional transformer experiment |
| `docs/` | Architecture notes and manual test plan |
| `model_handoff/` | Handoff instructions; generated model files are not tracked |

## Contributing

This is a split team project. Team 1 maintains `mobile/` and `ai/`; coordinate before changing shared documentation. Work on a branch and open a pull request rather than overwriting another team's work.
