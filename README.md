# AI Interviewer 🎙️

An AI-powered mock interview application built with **Flutter**, **FastAPI**, and **Google Gemini**. The app lets a candidate upload a PDF or DOCX resume, extracts structured resume details, and uses that context to personalize an interactive interview conducted through real-time audio.

## Features

- **Resume upload:** Select one PDF or DOCX file from the Flutter app.
- **Resume parsing:** Extracts resume text and asks a Gemini model to return structured details, including name, education, skills, experience, and projects.
- **Personalized interview context:** Builds an interviewer prompt from the extracted resume data.
- **Real-time voice interaction:** Streams microphone audio from Flutter to the FastAPI WebSocket endpoint and forwards Gemini-generated audio back to the app.
- **Audio playback:** Queues incoming audio chunks for playback using `flutter_soloud`.
- **Camera preview:** Displays a camera preview in the interview UI.
- **Connection heartbeat:** Uses WebSocket ping/pong messages to help detect disconnected sessions.
- **Temporary resume handling:** Uploaded files are removed by the backend after parsing; the current implementation does not persist resumes or interview history in a database.

## Tech Stack

| Area | Technology |
|---|---|
| Frontend | Flutter, Dart |
| Backend API | FastAPI, Python, Uvicorn |
| AI model integration | Google Gen AI SDK / Gemini |
| Real-time communication | WebSockets |
| Resume parsing | `pypdf`, `python-docx`, `python-magic-bin` |
| Audio capture | `record`, `permission_handler` |
| Audio playback | `flutter_soloud` |
| File upload | `file_picker`, `http`, `http_parser` |

## How It Works

1. The user selects a PDF or DOCX resume in the Flutter UI.
2. Flutter uploads the file to `POST /resume` as multipart form data.
3. FastAPI validates the file type and temporarily writes the file to `uploaded_files/`.
4. The resume service extracts text and sends it to Gemini for structured JSON extraction.
5. The backend deletes the temporary uploaded file and returns the extracted `resume_details`.
6. When the user starts an interview, Flutter opens a WebSocket connection to `/ws` and sends the resume details as the setup message.
7. Flutter streams microphone audio as base64-encoded PCM chunks.
8. FastAPI forwards audio to a Gemini Live session and relays generated audio chunks to Flutter.
9. Flutter decodes incoming audio chunks and sends them to the playback buffer.

## Project Structure

The following is the backend structure implied by the Python imports. Adapt the paths if your repository uses different names.

```text
ai-interviewer/
├── main.py
├── agent/
│   └── agent.py
├── services/
│   └── resume_service.py
├── uploaded_files/             # Temporary files; do not commit
├── requirements.txt
├── .env.example
├── .gitignore
└── frontend/                   # Flutter project
    ├── lib/
    │   ├── screens/
    │   │   └── chat_screen.dart
    │   ├── services/
    │   │   ├── mic_service.dart
    │   │   ├── playback_service.dart
    │   │   └── websocket_service.dart
    │   └── widgets/
    │       ├── camera_widget.dart
    │       ├── file_picker.dart
    │       └── waveform_widget.dart
    └── pubspec.yaml
```

## Prerequisites

- Python 3.10+ (use the version compatible with your installed Google Gen AI SDK)
- Flutter SDK and Dart
- A Google Gemini API key with access to the models you configure
- Git

## Backend Setup

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_REPOSITORY_DIRECTORY>
```

### 2. Create a virtual environment

Using `uv`:

```bash
uv venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies using the method your project uses. If you maintain a `requirements.txt`:

```bash
uv pip install -r requirements.txt
```

Alternatively, with pip:

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the location expected by your backend. The current Python code loads environment variables from the project directory.

Example:

```env
GOOGLE_GENAI_USE_VERTEXAI=FALSE
GOOGLE_API_KEY=your_google_gemini_api_key
PARSER_MODEL=gemini-3.5-flash-lite
GEMINI_MODEL=gemini-3.1-flash-live-preview
PORT=8000
```

Use model IDs that are currently available to your Google AI project. The defaults in code may change or may not be available for every account.

### 4. Start FastAPI

From the backend directory, run:

```bash
uv run uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Or, with the virtual environment activated:

```bash
python -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Open the interactive API documentation at:

- `http://127.0.0.1:8000/docs`

The backend exposes:

- `POST /resume` — accepts a multipart upload with the field name `resume`.
- `WS /ws` — accepts a JSON setup message containing `resume_details`, then handles audio and heartbeat messages.

## Flutter Setup

From the Flutter project directory:

```bash
flutter pub get
flutter run
```

**Update these URLs for your environment:**

- **Android emulator:** use `10.0.2.2` to reach the host computer.
- **Desktop on the same computer:** `127.0.0.1` may work.
- **Physical phone:** use the computer's LAN IP address and ensure both devices can reach each other.
- **Production:** use your deployed HTTPS API URL and secure WebSocket URL (`wss://`).

For Flutter web, ensure the backend's CORS and browser security configuration is appropriate for your deployed origin. Browsers generally block insecure `ws://` connections from an HTTPS page, so production web deployments should use `wss://`.

## Audio and WebSocket Protocol

The current client/server code uses JSON messages over the WebSocket.

### Client → server

Setup message:

```json
{
  "resume_details": {
    "name": "Candidate",
    "skills": ["Python", "Flutter"],
    "education": [],
    "experience": [],
    "projects": []
  }
}
```

Audio message:

```json
{
  "audio": "<base64-encoded PCM audio chunk>"
}
```

Heartbeat messages:

```json
{"type": "ping"}
```

The backend responds with:

```json
{"type": "pong"}
```

### Server → client

Audio response:

```json
{
  "audio": "<base64-encoded audio chunk>"
}
```

The backend can also send status messages such as `turn_complete`, `interrupted`, or an `error` message.

The microphone service captures mono PCM 16-bit audio at 16 kHz. The playback service configures SoLoud for mono 16-bit little-endian audio at 24 kHz. Confirm that the configured Gemini Live model emits audio in the format expected by the player; mismatched sample rates or formats can affect playback speed and quality.

## Troubleshooting

| Problem | Things to check |
|---|---|
| WebSocket cannot connect | Confirm FastAPI is running and that the URL is correct for the device/platform. |
| Resume upload returns `400` | Check that the selected file is PDF or DOCX and inspect the MIME type sent by the client. |
| Resume upload returns `500` | Check backend logs, model availability, API key configuration, and whether text could be extracted. |
| No audio is heard | Check microphone permissions, WebSocket messages, Gemini model access, audio sample rate/format, and player initialization. |
| Works on emulator but not on a phone | Replace `127.0.0.1` with the computer's reachable LAN address. |
| Browser blocks the connection | Check CORS and use secure `wss://` when the frontend is served over HTTPS. |

## Contributing

Issues, suggestions, and pull requests are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Submit a pull request with a clear description.

## License

MIT License

---

**Practice with purpose. Interview with confidence.**
