# Gesture-Controlled-Flappy-Bird
Gesture-Controlled Flappy Bird game built with Python, OpenCV, and MediaPipe that lets players control the bird using real-time hand gestures through a webcam.

🎮 Gesture-Controlled Flappy Bird (MediaPipe + OpenCV)

A real-time Gesture-Controlled Flappy Bird Game built using Python, OpenCV, and MediaPipe, where the bird is controlled using hand gestures captured through a webcam instead of keyboard input. This project combines computer vision, gesture recognition, and game logic to create a touchless interactive gaming experience.

🚀 Features

✋ Real-time hand gesture detection using MediaPipe

🎥 Webcam-based control (no keyboard required)

🐦 Classic Flappy Bird style gameplay

⚡ Smooth frame processing with OpenCV

🧠 Gesture-to-action mapping (hand up → bird jump)

📊 Score tracking system

🔁 Game restart support

🖥️ Lightweight and runs locally

🛠️ Tech Stack

Language: Python

Computer Vision: OpenCV

Gesture Tracking: MediaPipe

Game Logic: Python + NumPy

Camera Input: Webcam stream

📂 Project Structure
Gesture-Controlled-Flappy-Bird/
│
├── main.py                 # Main game loop
├── gesture_controller.py   # Hand gesture detection logic
├── bird.py                 # Bird behavior and physics
├── pipes.py                # Pipe generation and movement
├── utils.py                # Helper functions
│
├── assets/
│   ├── bird.png
│   ├── pipe.png
│   ├── background.png
│   └── sounds/
│
├── requirements.txt
└── README.md


(Adjust file names if your structure is different.)

🎯 How It Works

Webcam captures live video frames.

MediaPipe detects hand landmarks.

Specific hand gesture or palm height is tracked.

Gesture position is converted into a jump trigger.

Bird moves up when gesture condition is met.

Pipes spawn and move horizontally.

Collision detection checks for game over.

✋ Gesture Controls
Gesture	Action
Raise hand	Bird jumps
Lower hand	Bird falls
No hand detected	Gravity applies

You can customize gesture logic inside the gesture detection module.

📦 Installation
Step 1 — Clone the Repository
git clone https://github.com/your-username/Gesture-Controlled-Flappy-Bird.git
cd Gesture-Controlled-Flappy-Bird

Step 2 — Create Virtual Environment (Recommended)
python -m venv venv


Activate:

Windows

venv\Scripts\activate


Mac/Linux

source venv/bin/activate

Step 3 — Install Dependencies
pip install -r requirements.txt


If requirements file is not present:

pip install opencv-python mediapipe numpy

▶️ Run the Game
python main.py


Make sure your webcam is enabled.

⚙️ Requirements

Python 3.8+

Webcam

Good lighting for gesture detection

Minimum 4GB RAM recommended

🎮 Gameplay Tips

Keep your hand clearly visible to the camera

Avoid cluttered background

Maintain proper lighting

Stay within frame for best tracking

🧪 Possible Improvements

🎯 Multiple gesture commands

🧍 Full body pose control

🔊 Sound effects and music

🏆 High score leaderboard

🌐 Web version using WebRTC

🎨 Better graphics and animations

🤖 AI difficulty scaling

📸 Demo Ideas (Add to Repo)

You can add:

Gameplay screenshots

Short demo GIF

Demo video link

Gesture detection preview

Example section to add later:

## Demo

![Gameplay Demo](assets/demo.gif)

🧠 Learning Outcomes

This project helps understand:

Real-time computer vision pipelines

Hand landmark detection

Gesture-based control systems

Game physics and collision detection

Frame-by-frame video processing

Human-computer interaction design

🤝 Contributing

Contributions are welcome!

Steps:

Fork the repo

Create a new branch

Make changes

Commit

Push

Open Pull Request

📜 License

This project is open-source and available under the MIT License.

👨‍💻 Author

Sathwik Madasi
BTech Student — Full Stack & Game Development Enthusiast
Interested in Computer Vision, AI, and Interactive Systems
