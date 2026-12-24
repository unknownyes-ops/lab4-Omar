# Lab 4 – Platform as a Service (PaaS)

## Application
A small Flask application for the Cloud Computing practical session. The home page displays:

`Hello from PaaS Practical Session!`

## Run locally
1. Install Python 3.
2. Open a terminal in this folder.
3. Install dependencies: `pip install -r requirements.txt`
4. Start the application: `python app.py`
5. Open http://127.0.0.1:5000 in a browser.

## Deploy on Render
1. Push `app.py`, `requirements.txt`, and `render.yaml` to a GitHub repository.
2. Sign in to Render and choose **New → Web Service**.
3. Connect the GitHub repository.
4. Use the Python environment. Build command: `pip install -r requirements.txt`.
5. Start command: `gunicorn app:app`.
6. Deploy and open the URL Render provides.

The included `render.yaml` contains the same service configuration.

## Screenshot requirement
The lab specifically requires a screenshot showing the deployed web app URL. No GitHub or Render account was connected in this session, so a genuine live deployment screenshot cannot be produced here. Do not submit a fabricated image as proof. After deployment, capture the browser showing the actual `https://...onrender.com` URL and the app response, then place it in the `screenshots` folder.
