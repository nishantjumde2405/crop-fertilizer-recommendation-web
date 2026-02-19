# Deploying Your Crop Recommendation App to Render

This guide walks you through deploying your Flask application to **Render**, a cloud platform that makes deployment easy.

---

## Prerequisites

1.  **Valid GitHub Account**: You need this to host your code.
2.  **Render Account**: Create one at [dashboard.render.com](https://dashboard.render.com/).

---

## Step 1: Prepare Your Project for Deployment

Before deploying, ensure your project has these essential files (I have already checked these for you!):

-   `requirements.txt`: Lists all Python libraries your app needs.
-   `Procfile`: Tells Render how to start your app (`web: gunicorn app:app`).
-   `render.yaml`: (Optional but recommended) Automates the setup on Render.
-   **Model Files**: Ensure `crop_model.pkl`, `fertilizer_model.pkl`, etc., are in the same folder as `app.py`.

### 1. Initialize Git and Commit Changes
Open your terminal in `d:\FEAT\Minor Project\Web for reco` and run:

```bash
git init
git add .
git commit -m "Prepare for Render deploy"
```

### 2. Push to GitHub
1.  Create a **new repository** on JSON GitHub (do **not** add a README/gitignore yet).
2.  Run the commands GitHub gives you to push your existing code:

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

---

## Step 2: Deploy to Render

You have two options. **Option A is recommended** because it's automated.

### Option A: Blueprints (Recommended)
This uses the `render.yaml` file I created for you.

1.  Go to your [Render Dashboard](https://dashboard.render.com/).
2.  Click **New +** -> **Blueprint**.
3.  Connect your GitHub repository.
4.  Give your service a name (e.g., `crop-reco-app`).
5.  Click **Apply**.
6.  Render will automatically configure your service based on `render.yaml` (free plan, python environment, etc.).

### Option B: Manual Setup
If Blueprint doesn't work or you prefer manual control:

1.  Go to **New +** -> **Web Service**.
2.  Connect your GitHub repository.
3.  **Name**: `crop-reco-app` (or any unique name).
4.  **Region**: Choose the closest one (e.g., Singapore).
5.  **Branch**: `main`.
6.  **Root Directory**: Leave blank (unless your app is in a subfolder).
7.  **Runtime**: **Python 3**.
8.  **Build Command**: `pip install -r requirements.txt`
9.  **Start Command**: `gunicorn app:app`
10. **Plan**: Select **Free**.
11. Click **Create Web Service**.

---

## Step 3: Verify Deployment

1.  Wait for the build to finish. You can watch the "Logs" tab.
2.  Once you see "Your service is live", click the link at the top (e.g., `https://crop-reco-app.onrender.com`).
3.  **Test it!** Try entering some values to get a crop recommendation.

---

## Troubleshooting

-   **"ModuleNotFoundError"**: Check `requirements.txt`. Every library you `import` in Python must be listed there.
-   **"Internal Server Error"**: Usually means a file is missing. Check if your `.pkl` files were uploaded to GitHub (sometimes large files are ignored if you have a .gitignore).
-   **"Application Error"**: Check your Start Command. It must be `gunicorn app:app`.
