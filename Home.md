GesturePlay-YT-

GesturePlay-YT is a Python-based tool that lets you control YouTube videos using hand gestures via your webcam. This wiki will guide you through everything you need to know to install, use, and extend this project.



Table of Contents

1. [Getting Started](#getting-started)
2. [How It Works](#how-it-works)
3. [Supported Gestures](#supported-gestures)
4. [Installation Guide](#installation-guide)
5. [Troubleshooting](#troubleshooting)
6. [FAQ](#faq)


 Getting Started

- Clone the repository to your machine.
- Install dependencies using `pip install -r requirements.txt`.
- Run the app using `python main.py`.
- Open a YouTube video and control it using your hand gestures!



How It Works

- Uses OpenCV and MediaPipe to detect hand landmarks.
- Tracks hand position and gestures in real time.
- Maps gestures to YouTube shortcuts using PyAutoGUI.



Supported Gestures

| Gesture         | Action         |
|----------------|----------------|
| Open palm      | Play/Pause     |
| Hand up/down   | Volume control |
| Swipe left/right | Skip video   |


Installation Guide

Check the [README.md](https://github.com/yourusername/GesturePlay-YT/blob/main/README.md) for full installation instructions.


Troubleshooting

- If camera not detected → check permissions.
- If gestures not working → ensure good lighting and full hand visible.
- PyAutoGUI not clicking? Run Python as administrator.


 FAQ

**Q: Does it work on Mac/Linux?**  
A: Yes, it should work cross-platform as long as dependencies are supported.

**Q: Can I add my own gestures?**  
A: Yes! Modify `gesture_module.py` to add custom gesture logic.

