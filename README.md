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

## Publish to GitHub

1. Create a new repository on GitHub.
2. In your project folder run:

```bash
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin master
```

3. Share your repository link so others can clone or contribute.

## Deploy as a free website

This is a Flask app, so use a free Python host such as Render, Railway, or Replit. GitHub Pages only supports static sites.

### Example: Render

1. Sign up at https://render.com.
2. Create a new Web Service and connect your GitHub repo.
3. Use `python run.py` as the start command.
4. Set any required environment variables from `.env.example`.

### Example: Replit

1. Import the GitHub repo into Replit.
2. Set the run command to `python run.py`.
3. Add any environment secrets in the Replit UI.
