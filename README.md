# AI Squat Virtual Assistant

An offline, real-time squat assistant for Windows that uses a webcam, MediaPipe pose landmarks, OpenCV, and text-to-speech. It identifies the visible side of the body, measures knee and hip angles, checks squat depth, counts valid reps, and gives spoken coaching feedback.

![Dashboard preview](docs/dashboard-preview.svg)

## Features

- Real-time full-body pose tracking
- Left/right side selection based on landmark visibility
- Knee and hip angle calculation
- Valid rep counting after reaching required depth
- Partial-rep detection and spoken coaching
- Live overlay with angles, position, feedback, rep count, and timer
- Mirrored webcam view
- Fully local processing; video is not uploaded

## How it works

1. OpenCV captures frames from webcam `0`.
2. MediaPipe detects 33 body landmarks.
3. The app calculates knee and hip angles from the shoulder, hip, knee, and ankle landmarks.
4. The side with higher average visibility is selected.
5. The app transitions between `UP`, `GOING_DOWN`, and `DOWN`.
6. A rep is counted only when the user reaches both depth thresholds and returns to standing.
7. A background voice thread speaks coaching messages without blocking the camera loop.

## Requirements

- Windows 10/11
- Python 3.10 or 3.11 (64-bit)
- A webcam
- Speakers or headphones
- Internet access only for installation

## Installation

Open **PowerShell** in the project folder.

```powershell
# 1. Create a virtual environment
py -3.11 -m venv .venv

# 2. Activate it
.\.venv\Scripts\Activate.ps1

# 3. Upgrade package tooling
python -m pip install --upgrade pip setuptools wheel

# 4. Install project dependencies
python -m pip install -r requirements.txt
```

If PowerShell blocks activation, allow scripts for your current user:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Then activate the environment again.

## Run the application

```powershell
python virualpose.py
```

Position yourself sideways to the camera so your shoulder, hip, knee, and ankle remain visible. Press `Q` in the camera window to stop.

## Dashboard / live overlay

The live window is the dashboard. It displays:

| Item | Meaning |
| --- | --- |
| Knee Angle | Current selected-side knee angle |
| Hip Angle | Current selected-side hip angle |
| REPS | Number of valid completed squats |
| Position | `UP`, `GOING_DOWN`, or `DOWN` |
| Feedback | `READY`, `GOOD DEPTH`, `GOOD REP`, or partial-rep feedback |
| Time | Workout duration |

The preview below illustrates the layout:

![Live dashboard preview](docs/dashboard-preview.svg)

## Sample workout image

This online fitness image is included as a README/sample reference. It is not used by the application.

![Sample workout image](docs/sample-workout.jpg)

Image source: [Unsplash](https://images.unsplash.com/photo-1574680096145-d05b474e2155). The image is provided under the Unsplash License.

## Squat thresholds

The current thresholds are defined near the top of `virualpose.py`:

```python
KNEE_UP = 160
HIP_UP = 160
KNEE_DOWN = 120
HIP_DOWN = 125
```

- Standing requires both angles to be at least `160°`.
- Good depth requires knee angle `<= 120°` and hip angle `<= 125°`.
- A partial squat is not counted.

You can tune these values for your body or camera angle.

## Controls and feedback

- `Q`: close the application
- `Good depth`: spoken when both depth thresholds are reached
- `Partial rep`: spoken when a rep does not reach the required depth
- `Good! Rep N completed`: spoken after a valid rep

## Troubleshooting

### `Could not open webcam`

- Close apps that may be using the camera.
- Confirm the camera is enabled in Windows Privacy settings.
- Check that `cv2.VideoCapture(0)` selects the correct camera.
- Try another camera index, for example `cv2.VideoCapture(1)`.

### `ModuleNotFoundError`

Activate the virtual environment and reinstall:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### No person detected

- Stand sideways.
- Improve room lighting.
- Keep your full body in the frame.
- Move away from a busy background.

### Voice output is missing

- Check Windows audio output.
- Confirm the selected voice is available.
- Run `python -c "import pyttsx3; pyttsx3.init().say('Test'); pyttsx3.init().runAndWait()"`.

## Project structure

```text
ai-squat-virtual-assistant/
├── virualpose.py               # Main application
├── requirements.txt            # Reproducible Python dependencies
├── README.md                   # Project documentation
├── LICENSE                     # MIT license
├── .gitignore                  # Git exclusions
└── docs/
    ├── dashboard-preview.svg    # Dashboard concept image
    └── sample-workout.jpg      # Online sample image
```

## Privacy

The app processes webcam frames locally and does not send video or workout data to a server. Closing the app releases the camera and MediaPipe resources.

## GitHub setup

After creating a repository on GitHub:

```powershell
git init
git add .
git commit -m "Initial commit: AI Squat Virtual Assistant"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ai-squat-virtual-assistant.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

## License

This project is licensed under the [MIT License](LICENSE).
