# Free Cloud Deployment Guide

This app can be deployed online so you do not need to keep Command Prompt open.

## Best Free Option

Use Render free web service:

```text
https://fedmsme-pdm.onrender.com
```

Your exact URL will depend on the service name you choose.

Important: a free Render app may sleep after inactivity. The first visit after sleep can take some time to load. For a capstone demo, open the URL a few minutes before presenting.

## About Free Domains

A real custom domain like:

```text
fedmsme.com
myproject.in
```

normally costs money.

What you can get for free is a hosting subdomain:

```text
your-app-name.onrender.com
your-username.pythonanywhere.com
your-space-name.hf.space
```

That is enough for showing the project publicly.

## Deploy On Render Without Terminal

1. Create a GitHub account or login.
2. Create a new repository, for example:

```text
fedmsme-pdm
```

3. Upload all project files into that GitHub repository.
4. Go to Render:

```text
https://render.com
```

5. Click New, then Web Service.
6. Connect your GitHub repository.
7. Use these settings:

```text
Name: fedmsme-pdm
Runtime: Python
Build Command: pip install -r requirements.txt
Start Command: python run_app.py --host 0.0.0.0 --port $PORT
Plan: Free
```

8. Click Deploy.
9. After build finishes, Render gives you a public URL like:

```text
https://fedmsme-pdm.onrender.com
```

## Login After Deployment

```text
Email: admin@demo.msme
Password: demo1234
```

## Notes

- Demo data is automatically created when the app starts.
- Free hosting storage can reset during redeploys/restarts, so use it as a demo system.
- For permanent user accounts and uploaded data, connect a real hosted database later.

