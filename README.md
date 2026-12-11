# Real-Time Chat Application

## 1. Introduction
This project is a Real-Time Chat Application that allows users to communicate with each other through instant text messaging. Messages are delivered in real time without refreshing the page.

## 2. Objective
- Develop a real-time messaging application.
- Allow users to send and receive messages instantly.
- Provide a simple and user-friendly interface.
- Enable communication between multiple users.

## 3. Features
- User registration and login.
- Real-time message sending and receiving.
- Multiple users can communicate.
- Display sender names and timestamps.
- Simple and responsive user interface.
- Chat history (if implemented).

## 4. Technologies Used
- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python (Flask)
- **Real-Time Communication:** Socket.IO
- **Database:** SQLite
- **Version Control:** Git and GitHub

## 5. Working Principle
1. Users register or log in to the application.
2. Users connect to the chat server.
3. A user sends a message.
4. The server receives the message and broadcasts it to connected users.
5. Other users receive the message instantly.

## 6. Project Structure

```text
Real-Time-Chat-Application/
│
├── app.py
├── templates/
│   └── index.html
├── static/
│   ├── style.css
│   └── script.js
├── database/
├── requirements.txt
└── README.md
```

## 7. Installation and Execution

**Step 1: Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

**Step 2: Open the project folder**

```bash
cd Real-Time-Chat-Application
```

**Step 3: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 4: Run the application**

```bash
python app.py
```

**Step 5: Open in browser**

```text
http://127.0.0.1:5000
```

## 8. Applications
- Personal communication.
- Team collaboration.
- Online discussion platforms.
- Real-time messaging systems.

## 9. Conclusion
The Real-Time Chat Application demonstrates the implementation of instant messaging using Python and Socket.IO. This project provides practical knowledge of frontend development, backend programming, database integration and real-time communication.