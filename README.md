# AvatarCreatorAI 🎨

**AvatarCreatorAI** is a web-based avatar creator built using Python Flask, HTML, CSS, and JavaScript. It allows users to customize illustrated avatars using SVG graphics and export their creations as PNG or SVG files.

## ✨ Features

- Customize illustrated avatars.
- Choose different visual features, styles, and colors.
- Preview avatar designs in the browser.
- Export avatars in PNG and SVG formats.
- Responsive and interactive web interface.
- Flask backend with API endpoints.

## 🛠️ Technologies Used

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python, Flask
- **Graphics:** SVG vector graphics
- **Deployment:** Render
- **Version Control:** Git and GitHub

**AI Integration:** This version uses custom JavaScript and SVG graphics. It does not currently integrate a real AI model or external AI API.

## 📁 Project Structure

```text
AvatarCreatorAI_Capstone/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── docs/
│   └── PROJECT_REPORT.md
├── templates/
│   └── index.html
└── static/
    ├── css/
    │   └── styles.css
    └── js/
        └── app.js
```

## ⚙️ Installation

### Prerequisites

- Python 3
- Git
- Visual Studio Code (recommended)

### 1. Clone the repository

```bash
git clone https://github.com/lakshmideepak2007/AvatarCreatorAI-Capstone.git
```

### 2. Enter the project directory

```bash
cd AvatarCreatorAI-Capstone/AvatarCreatorAI_Capstone
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 6. Run the application

```bash
python app.py
```

Open your browser at:

http://127.0.0.1:5000

## 🚀 Deployment

This project can be deployed as a Python web service on Render.

- **Root Directory:** `AvatarCreatorAI_Capstone`
- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `gunicorn app:app`

After deployment, use the public URL provided by Render to access the application.

## 🔌 API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Check application health |
| GET | `/api/presets` | Retrieve available presets |
| POST | `/api/feedback` | Submit feedback |

## 🎯 Project Objective

The objective of this project is to develop an interactive web application for creating and customizing illustrated avatars while learning frontend development, Python Flask, API development, and web deployment.

## 🔮 Future Enhancements

- Integrate a real AI model or image-generation API.
- Add AI-powered avatar suggestions.
- Introduce more avatar styles and customization options.
- Add user accounts and save avatar designs.

## 👨‍💻 Author

**Lakshmi Deepak Yarlapalli**

GitHub: https://github.com/lakshmideepak2007

---

*Developed as a capstone project for learning and demonstrating web application development.*
