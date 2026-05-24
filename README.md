# EduPath AI

A personal AI-powered learning and scholarship coach.

## Features
- Smart study plan generator
- Scholarship interview question generator
- Answer enhancement
- Answer evaluation
- Progress dashboard
- Works with OpenRouter API
- Has safe fallback if no API key is provided

## Setup

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Mac/Linux:

```bash
source venv/bin/activate
```

Install requirements:

```bash
pip install -r requirements.txt
```

Create `.env` file:

```bash
copy .env.example .env
```

On Mac/Linux:

```bash
cp .env.example .env
```

Then edit `.env` and add your OpenRouter key.

Run:

```bash
python run.py
```

Open:

```text
http://127.0.0.1:5000
```
