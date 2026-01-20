# 🐍 Python Mini Projects Collection

A collection of beginner-friendly Python projects covering various domains including automation, APIs, gaming, AI, and utility tools. Each project demonstrates practical Python programming concepts and can be used as learning resources or starting points for larger applications.

---

## 📋 Table of Contents

1. [Drink Water Reminder App](#1-drink-water-reminder-app)
2. [News App Using APIs](#2-news-app-using-apis)
3. [Simple Calculator](#3-simple-calculator)
4. [AI Powered Virtual Assistant](#4-ai-powered-virtual-assistant)
5. [Merge PDFs](#5-merge-pdfs)
6. [Who Wants to Be a Millionaire Game](#6-who-wants-to-be-a-millionaire-game)
7. [File Organizer](#7-file-organizer)
8. [QR Code Generator](#8-qr-code-generator)

---

## 📊 Project Overview Table

| # | Project Name | Libraries Used | Difficulty | Category | Key Concepts |
|---|--------------|----------------|------------|----------|--------------|
| 1 | Drink Water Reminder | `plyer`, `time` | ⭐ Easy | Health/Automation | Desktop notifications, Infinite loops, Time scheduling |
| 2 | News App Using APIs | `requests` | ⭐⭐ Medium | API Integration | REST APIs, JSON parsing, HTTP requests |
| 3 | Simple Calculator | Built-in | ⭐ Easy | Utility | Match-case statements, User input, Exception handling |
| 4 | AI Virtual Assistant | `openai` | ⭐⭐⭐ Advanced | AI/ML | OpenAI API, Chat completions, Conversation context |
| 5 | Merge PDFs | `PyPDF2` | ⭐⭐ Medium | Document Processing | PDF manipulation, File I/O, Loops |
| 6 | Millionaire Game | Built-in | ⭐⭐ Medium | Gaming | Lists, Conditional logic, Game loops |
| 7 | File Organizer | `os` | ⭐⭐ Medium | Automation | File system operations, Directory management |
| 8 | QR Code Generator | `qrcode` | ⭐ Easy | Utility | Image generation, QR encoding |

---

## 📖 Detailed Project Descriptions

### 1. Drink Water Reminder App
**File:** `Build a Drink Water Reminder App.py`

#### Description
A health-focused application that sends desktop notifications every hour reminding users to drink water. Perfect for staying hydrated during long work sessions.

#### Workflow
```
Start → Display Console Message → Send Desktop Notification → Wait 1 Hour → Repeat
```

#### Use Cases
- 💧 Personal health reminder during work
- 🏢 Office wellness programs
- 🎮 Gaming sessions hydration reminder
- 📚 Study session health breaks

#### Installation
```bash
pip install plyer
```

---

### 2. News App Using APIs
**File:** `Build a News App Using APIs.py`

#### Description
A command-line news aggregator that fetches the latest news articles based on user-specified topics using the NewsAPI service.

#### Workflow
```
Start → Get User Topic → Build API URL → Fetch News Data → Parse JSON → Display Articles with Links → End
```

#### Use Cases
- 📰 Stay updated on specific topics
- 🔍 Research tool for journalists
- 📊 Market/industry news monitoring
- 🎓 Educational current events research

#### Installation
```bash
pip install requests
```

#### Note
Requires a free API key from [NewsAPI.org](https://newsapi.org/)

---

### 3. Simple Calculator
**File:** `Build a Simple Calculator.py`

#### Description
A basic command-line calculator supporting addition, subtraction, multiplication, and division with error handling for invalid inputs.

#### Workflow
```
Start → Input First Number → Input Second Number → Select Operation (+,-,*,/) → Calculate Result → Display Result → End
```

#### Use Cases
- 🧮 Quick mathematical calculations
- 📚 Learning Python match-case syntax
- 🔢 Basic arithmetic operations
- 👨‍💻 Beginner programming practice

#### Installation
No external libraries required (Python 3.10+ for match-case)

---

### 4. AI Powered Virtual Assistant
**File:** `Build an AI Powered Virtual Assistant.py`

#### Description
An interactive AI chatbot named "Jarvis" powered by OpenAI's GPT-4 model. Maintains conversation context for natural, flowing dialogue.

#### Workflow
```
Start → Initialize OpenAI Client → Greet User → Get User Input → Send to GPT-4 API → Receive Response → Display Response → Store in Context → Repeat
```

#### Use Cases
- 🤖 Personal AI assistant
- 💬 Conversational AI exploration
- 📝 Writing assistance
- 🧠 Brainstorming partner
- 🎓 Educational Q&A system

#### Installation
```bash
pip install openai
```

#### Note
Requires an OpenAI API key with GPT-4 access

---

### 5. Merge PDFs
**File:** `Merge PDFs using Python.py`

#### Description
A utility to combine multiple PDF files into a single merged document. Users specify how many PDFs to merge and provide filenames.

#### Workflow
```
Start → Input Number of PDFs → Loop: Get PDF Names → Append PDFs to Merger → Write Merged File → Close Merger → End
```

#### Use Cases
- 📄 Combining report sections
- 📚 Merging book chapters
- 📋 Consolidating invoices/receipts
- 🎓 Combining assignment submissions
- 📁 Document archival

#### Installation
```bash
pip install PyPDF2
```

---

### 6. Who Wants to Be a Millionaire Game
**File:** `Who wants to be a Millionaire Game.py`

#### Description
A quiz game inspired by the famous TV show. Players answer multiple-choice questions to win increasing prize amounts. One wrong answer ends the game!

#### Workflow
```
Start → Display Question → Show 4 Options → Get Player Answer → Check Answer → If Correct: Award Prize & Next Question → If Wrong: Game Over → Continue Until All Questions Answered or Wrong Answer
```

#### Use Cases
- 🎮 Entertainment/casual gaming
- 🎓 Educational quiz tool
- 🏫 Classroom learning games
- 🎉 Party games
- 🧠 Knowledge testing

#### Installation
No external libraries required

#### Prize Ladder
| Question | Prize (₹) |
|----------|-----------|
| 1 | 1,00,000 |
| 2 | 3,20,000 |
| 3 | 4,00,000 |
| 4 | 4,50,000 |
| 5 | 5,00,000 |
| 6 | 10,00,000 |
| 7 | 20,00,000 |
| 8 | 30,00,000 |
| 9 | 40,00,000 |
| 10 | 50,00,000 |
| 11 | 60,00,000 |

---

### 7. File Organizer
**File:** `Build a File Organizer using Python/main.py`

#### Description
An automation script that organizes files by their extensions. Currently configured to move JPG images into an "images" folder with renamed filenames.

#### Workflow
```
Start → List All Files in Directory → Filter by Extension → Check if Target Folder Exists → Create Folder if Needed → Move & Rename Files → End
```

#### Use Cases
- 🗂️ Organizing downloaded files
- 📷 Photo library management
- 📁 Desktop cleanup automation
- 💼 Project file organization
- 🔄 Batch file renaming

#### Installation
No external libraries required (uses built-in `os` module)

---

### 8. QR Code Generator
**File:** `Build a QR Code Generator using Python/main.py`

#### Description
A simple tool to generate QR codes from any URL. Users provide a URL and filename, and the app creates a PNG image of the QR code.

#### Workflow
```
Start → Input URL → Input Filename → Add .png Extension if Missing → Generate QR Code → Save as PNG Image → End
```

#### Use Cases
- 🔗 Sharing website links
- 📱 Mobile-friendly link sharing
- 🎫 Event ticket generation
- 💳 Payment link QR codes
- 📍 Location sharing
- 📧 Contact information sharing

#### Installation
```bash
pip install qrcode[pil]
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10 or higher (for match-case syntax support)
- pip (Python package manager)

### Installation Steps

1. **Clone or download this repository**

2. **Install all dependencies at once:**
```bash
pip install plyer requests openai PyPDF2 qrcode[pil]
```

3. **Run any project:**
```bash
python "Build a Simple Calculator.py"
```

---

## 📁 Project Structure

```
📦 Python Mini Projects
├── 📄 Build a Drink Water Reminder App.py
├── 📄 Build a News App Using APIs.py
├── 📄 Build a Simple Calculator.py
├── 📄 Build an AI Powered Virtual Assistant.py
├── 📄 Merge PDFs using Python.py
├── 📄 Who wants to be a Millionaire Game.py
├── 📂 Build a File Organizer using Python/
│   └── 📄 main.py
├── 📂 Build a QR Code Generator using Python/
│   └── 📄 main.py
└── 📄 README.md
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python 3.10+ | Core programming language |
| plyer | Desktop notifications |
| requests | HTTP API calls |
| openai | GPT-4 AI integration |
| PyPDF2 | PDF manipulation |
| qrcode | QR code generation |
| os | File system operations |

---

## 📝 License

This project collection is open-source and available for educational purposes.

---

## 🤝 Contributing

Feel free to fork this repository and add your own Python mini-projects!

---

## 📞 Support

If you have any questions or need help with any project, feel free to open an issue.

---

**Happy Coding! 🎉**
