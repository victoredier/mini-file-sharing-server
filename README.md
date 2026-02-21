# 📁 Mini File Sharing Server

> A lightweight, zero-dependency local file sharing server built with Flask. Share files across any device on your network in seconds — no cloud, no sign-up, no fuss.

---

## ✨ Features

- 📤 **Upload files** directly from your browser
- 📥 **Download files** on any device connected to the same network
- 🗑️ **Delete files** with a single click
- 📐 **File size display** — human-readable (B, KB, MB, GB)
- 📱 **Responsive UI** — works great on mobile
- 🎨 **Clean, modern UI** — gradient design with smooth hover animations
- 🔒 **Secure filenames** via `werkzeug`'s `secure_filename`

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/victoredier/mini-file-sharing-server.git
cd mini-file-sharing-server

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate       # macOS/Linux
venv\Scripts\activate          # Windows

# 3. Install dependencies
pip install -r requirements.txt
```

### Running the Server

```bash
python app.py
```

The server will start and display your access URLs:

```
==================================================
🚀 File Sharing Server Starting...
==================================================

Access the server from any device on your network:
  • This device:   http://localhost:5000
  • Other devices: http://YOUR_LOCAL_IP:5000
==================================================
```

Open `http://localhost:5000` in your browser to get started.

> **Tip:** To share with other devices on the same Wi-Fi, find your local IP first:
> - **macOS/Linux:** `ifconfig` or `ip addr`
> - **Windows:** `ipconfig`

---

## 📂 Project Structure

```
mini-file-sharing-server/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── shared_files/       # Uploaded files are stored here (gitignored)
└── .gitignore
```

---

## ⚙️ Configuration

You can tweak these constants at the top of `app.py`:

| Variable | Default | Description |
|---|---|---|
| `UPLOAD_FOLDER` | `shared_files/` | Directory where uploaded files are stored |
| `ALLOWED_EXTENSIONS` | `txt, pdf, png, jpg, gif, doc, docx, zip, mp3, mp4, avi` | Whitelisted file types |
| `MAX_FILE_SIZE` | `500 MB` | Maximum upload size |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | [Flask 3.0](https://flask.palletsprojects.com/) |
| Templating | Jinja2 (inline `render_template_string`) |
| File handling | [Werkzeug 3.0](https://werkzeug.palletsprojects.com/) |
| Frontend | Vanilla HTML + CSS |

---

## 📜 License

MIT — feel free to use, modify, and share.
