# JIBONMESH — Team 1: Mobile App + AI

## Ownership
- Flutter Android application: SOS form, location, SQLite, Nearby Connections, offline relay, settings and sync client.
- AI dataset preparation, preprocessing, classical model training/evaluation, optional Bangla transformer experiments.
- Deliver model artifacts and evaluation reports to Team 2 for backend integration.

## Windows 11 setup
Install:
1. Python 3.11 or 3.12 (enable “Add Python to PATH”).
2. Flutter SDK and Android Studio with Android SDK.
3. Git for Windows.
4. An Android phone with Developer Options and USB debugging enabled (or an Android emulator).

Open PowerShell in this extracted folder.

### A. Build and run the mobile app
```powershell
python mobile\tools\build_project.py
cd mobile\app
flutter pub get
flutter doctor
flutter devices
flutter run
```
To build a release APK:
```powershell
flutter build apk --release
```
APK output:
`mobile\app\build\app\outputs\flutter-apk\app-release.apk`

### B. Train AI models
Open a second PowerShell window at this package root:
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r ai\requirements-training.txt
python ai\generate_dataset.py
python ai\train_classical.py --models-out model_handoff
```
The trained category and urgency `.joblib` files and `model_meta.json` will be created in `model_handoff\`. Send those generated artifacts securely to Team 2 for integration into `backend\models\`. Do not commit generated model binaries unless the team explicitly agrees.

Optional transformer experiment (requires a suitable GPU runtime and substantial downloads):
```powershell
pip install -r ai\requirements.txt
python ai\train_transformer.py --task category
python ai\train_transformer.py --task urgency
```
The transformer script is experimental; it is not the backend's default inference model.

## AI ↔ Backend handoff
Team 1 owns `ai/` (dataset and training). Team 2 owns `backend/app/ai_service.py` (API-side inference integration). Keep the output filenames compatible:
- `category_model.joblib`
- `urgency_model.joblib`
- `model_meta.json`

Copy those files into Team 2's `backend\models\` folder. The backend can still run with its documented keyword-rule fallback if no trained artifacts are supplied.

## GitHub workflow
Both teammates should work in the same original repository, not create unrelated repositories from these partial ZIPs:
1. Clone the shared repository.
2. Create a personal branch from `main`.
3. Copy/update only your owned folders: `mobile/`, `ai/`, and relevant docs.
4. Commit and push your branch; open a Pull Request to `main`.
5. Do not overwrite Team 2's `backend/` or `dashboard/` work.

Example:
```powershell
git clone https://github.com/Rayhan043/JIBONMESH.git
cd JIBONMESH
git switch -c team1/mobile-ai
# copy your assigned mobile/ and ai/ changes into this clone
git add mobile ai docs
git commit -m "Update mobile app and AI training"
git push -u origin team1/mobile-ai
```

## Important
- This package contains the source files present in the uploaded ZIP, not the separately generated APK or deployment credentials.
- Never commit `.env`, `.env.local`, database files, API keys, passwords, signing keys, or private user data.
- The starter dataset is synthetic. Report its evaluation scores as synthetic-data results, not real-world disaster accuracy.
- Android Nearby/background behavior varies by device and Android version; validate on physical phones.
