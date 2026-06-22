# Telangana e-Governance Prototypes

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-00a67d.svg)
![Jinja2](https://img.shields.io/badge/Jinja2-3.1+-red.svg)

A centralized repository for rapid prototyping and hosting of digital governance portals for the state of Telangana. This platform provides an immediate, scalable interface for showcasing state-of-the-art e-governance dashboards, citizen services, and administrative interfaces.

## 🚀 Features

- **Dynamic Portal Discovery**: Automatically scans and lists newly deployed portals within the `static/portals/` directory.
- **FastAPI Backend**: High-performance backend routing serving static HTML/CSS/JS and dynamic Jinja2 templates.
- **Agentic Generation Ready**: Designed to natively host outputs from autonomous AI agents generating UI/UX components.
- **Zero-Downtime Updates**: Drop new static builds into the directory and they instantly appear on the index dashboard.

## 📁 Project Structure

```text
tg-gov-portals/
├── app/
│   └── main.py          # FastAPI application & dynamic routing
├── static/
│   └── portals/         # Drop new frontend builds here
├── templates/
│   └── index.html       # Jinja2 dashboard template
└── requirements.txt     # Python dependencies
```

## 🛠️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd tg-gov-portals
   ```

2. **Create a Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Server**
   ```bash
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```

5. **View Dashboard**
   Navigate to `http://localhost:8000` to access the e-Governance prototype directory.
