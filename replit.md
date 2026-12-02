# Imported static website

The website is the existing root `index.html`. It requires no installed packages or secrets.

## Preview

Run the **Preview website** workflow, which serves the project with:

```sh
python3 -m http.server 5000 --bind 0.0.0.0
```

This Python server is for workspace preview only. Production is configured as a Static deployment with the project root as the public directory.

## Publishing

Use Replit's Publishing tool to publish. Publishing configuration alone does not make the site live.

The imported JavaScript currently redirects to `www.google.com` plus the URL fragment. Because the destination has no URL scheme, browsers treat it as a local path and show a 404. The browser preview confirmed this behavior. The user explicitly chose to keep the file unchanged and publish this version despite the existing error.
