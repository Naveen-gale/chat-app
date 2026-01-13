Real-Time Chat Room Application (Flask + Socket.IO)

This is a real-time multi-room chat application built using Flask and Flask-SocketIO.
Users can create private chat rooms or join existing ones using a unique room code and chat instantly with others.

🚀 Features

Create a new chat room with a unique code

Join an existing room using room code

Real-time messaging using WebSockets

Shows when a user joins or leaves the room

Automatic room deletion when all users leave

Simple and fast UI

No database required (in-memory rooms)

🧠 Tech Stack

Backend: Flask, Flask-SocketIO

Real-time Communication: WebSockets

Frontend: HTML, CSS, JavaScript

Session Handling: Flask sessions

📁 Project Structure
project/
│
├── app.py
├── templates/
│   ├── home.html
│   └── room.html
├── static/
│   ├── style.css
│   └── script.js

🔑 Setup Instructions

Install dependencies:

pip install flask flask-socketio


Run the application:

python app.py


Open browser:

http://127.0.0.1:5000/

🧪 How It Works

User enters their name

Chooses to:

Create a new room

Or join an existing room using code

A unique room code is generated

Users inside the same room can:

Send messages

See join/leave notifications

When the last user leaves:

Room is deleted automatically

🧩 Core Logic

Room Code Generator:

Generates random uppercase codes

Ensures uniqueness

Room Data Structure:

rooms = {
  "ABCD": {
    "members": 2,
    "messages": []
  }
}

🎯 Use Cases

Group chat apps

Study group discussions

Mini-project for real-time systems

WebSocket learning project

👨‍💻 Built By

Naveen – Student Developer from Hubli 🇮🇳

Frontend:
HTML, CSS (Tailwind), JavaScript, React

Backend:
Node.js, Express, Flask

Database:
Firebase, MongoDB
