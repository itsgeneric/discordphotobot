# Discord Face-Clustering Bot

A Discord bot that finds faces in images posted to a server, groups them by identity, and lets members tag who is who.

This is the prototype behind the paper **"Face Recognition Models for Social Media"** (Anirudh R, Dikshith Manjunatha, Manjunatha S; 2025 9th International Conference on Computational System and Information Technology for Sustainable Solutions, CSITSS, IEEE; DOI: [10.1109/CSITSS67709.2025.11294712](https://doi.org/10.1109/CSITSS67709.2025.11294712)). The paper compares KNN, SVM, FaceNet, HOG and CNN models for accuracy, latency and cloud cost. Its final design is a hybrid that runs the CNN only when HOG fails, reaching 95% accuracy at about 0.9 s per image. This repository contains the HOG-based pipeline.

## How it works

1. **Detection:** finds faces with the HOG detector from [`face_recognition`](https://github.com/ageitgey/face_recognition) (dlib) on OpenCV-loaded images.
2. **Embedding:** encodes each detected face as a 128-dimensional vector.
3. **Clustering:** groups the vectors with **DBSCAN** (`eps = 0.5`). DBSCAN needs no preset number of people, so new identities and outliers are handled naturally.
4. **Tagging:** members link a cluster to a Discord user through slash commands, and the mapping persists between runs.

## Stack

Python · discord.py (slash commands) · face_recognition / dlib · OpenCV · scikit-learn · Docker

## Running it

```bash
pip install -r requirements.txt
# put your bot token in main.py (DISCORD_PUBLIC_KEY), or better, read it from an environment variable
python main.py
```

A `Dockerfile` is included for container deployment.
