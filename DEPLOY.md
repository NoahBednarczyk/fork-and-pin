# Deploying Fork & Pin

This is a static site: plain HTML, JSON data files and a Stockfish WebAssembly engine. There is no build step.

## 1. GitHub
Create a public repo named `fork-and-pin`, then run these commands in this folder:

    git remote add origin https://github.com/<your-user>/fork-and-pin.git
    git push -u origin main

## 2. Render
Option 1 is a Blueprint: in the Render dashboard choose New → Blueprint, pick the repo, and Render reads `render.yaml`.

Option 2 is a plain static site: choose New → Static Site and pick the repo. Leave the build command empty and set the publish directory to `.`.

The site works on Render's free plan.

## Local test

    python3 -m http.server 8000

Then open http://localhost:8000.
