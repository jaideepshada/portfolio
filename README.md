# Jaideep Singh Hada Portfolio

A simple static portfolio website for Jaideep Singh Hada featuring a personal homepage, resume viewer, and certificate viewer pages.

## Overview

This repository contains a responsive HTML/CSS portfolio site built without JavaScript, using clean modern typography and a lightweight viewer layout for PDF and image assets.

## Files

- `index.html` — main personal portfolio landing page
- `resume.html` — resume viewer page with embedded PDF preview and download/open controls
- `certificate-edureka.html` — Edureka certificate viewer page
- `certificate-ibm.html` — IBM certificate viewer page
- `viewer.css` — shared styles for the resume and certificate viewer pages
- `Resume_20thMAY.pdf` — resume document displayed in `resume.html`
- `Certificate_1.png` — Edureka certificate image displayed in `certificate-edureka.html`
- `IBM_cert.png` — IBM certificate image displayed in `certificate-ibm.html`
- `image/` — image folder for additional assets

## Usage

1. Open `index.html` in a browser.
2. Use the navigation or certificate links to view the resume or certificates.
3. On viewer pages, use the download or open buttons to save or open the asset in a new tab.

## Notes

- The website uses Google Fonts for typography.
- All pages are static and can be hosted on any static web server or GitHub Pages.

## Deployment

To deploy, copy the repository contents to any static web hosting provider, or simply serve the folder locally.

Example local preview using Python:

```bash
cd /Users/jerry/Downloads/portfolio
python3 -m http.server 8000
```

Then open `http://localhost:8000/index.html` in your browser.
