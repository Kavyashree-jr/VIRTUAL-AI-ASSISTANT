# VIRTUAL-AI-ASSISTANT
The Virtual AI Assistant project was developed with the idea of making every day digital interactions easier and more accessible, especially for visually impaired users. The assistant was built using Python, Speech Recognition, TensorFlow Lite, HTML, CSS, JavaScript, and the Eel framework for frontend-backend communication. 
how to work on this code

Step 1 — Install Python
Download and install Python 3.10 or 3.12 from:
👉 https://www.python.org/downloads/
During installation, check the box that says Add Python to PATH
#VScode
Step 2 — Clone the Project
Open terminal/command prompt and run:
bashgit clone https://github.com/Kavyashree-jr/VIRTUAL-AI-ASSISTANT.git
cd VIRTUAL-AI-ASSISTANT

Step 3 — Create Virtual Environment
bashpython -m venv envzeno
envzeno\Scripts\activate
You should see (envzeno) appear in your terminal — that means it's active.

Step 4 — Install Dependencies
bashpip install eel
pip install speechrecognition
pip install pyttsx3
pip install tensorflow
pip install opencv-python
pip install pyaudio
pip install face_recognition
Or all at once if you have requirements.txt:
bashpip install -r requirements.txt

Step 5 — Install CMake (needed for face_recognition)
bashpip install cmake
pip install dlib
pip install face_recognition

Step 6 — Make Sure Chrome is Installed
The assistant opens automatically in Google Chrome. Download it from:
👉 https://www.google.com/chrome

Step 7 — Allow Microphone & Camera Access

Go to Windows Settings → Privacy → Microphone → Turn ON
Go to Windows Settings → Privacy → Camera → Turn ON


Step 8 — Run the Project
bashpython run.py
