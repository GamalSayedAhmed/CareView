# CareView — AI Healthcare Platform

An AI-powered healthcare platform combining an NLP-based chatbot and a computer-vision pose-estimation system with core clinic operations — scheduling, payments, and inventory — in a single application.

## Overview

CareView was built to bring patient-facing AI features and day-to-day clinic operations together in one platform, instead of stitching together separate tools for booking, patient interaction, and movement analysis.

## Features

- **NLP Chatbot** — handles patient-facing conversations for triage-style Q&A and general assistance.
- **Pose Estimation (Computer Vision)** — analyzes patient movement/posture for healthcare use cases such as physiotherapy or mobility tracking.
- **Scheduling Module** — appointment booking and calendar management.
- **Payments Module** — handles billing and payment workflows.
- **Inventory Module** — tracks clinic supplies and stock levels.

## Tech Stack

- **Language:** Python
- **AI/ML:** Natural Language Processing (NLP), Computer Vision (pose estimation)
- **Domain:** Healthcare / HealthTech

## Architecture

```
Patient Interaction ──► NLP Chatbot ──┐
                                       ├──► Platform Core ──► Scheduling / Payments / Inventory
Camera Input ─────────► Pose Estimation ──┘
```

## Getting Started

```bash
git clone https://github.com/<your-username>/careview.git
cd careview
pip install -r requirements.txt
python app.py
```

> Update the commands above to match your actual entry point and dependency file once the repo is finalized.

## Project Context

Built as an independent project applying NLP and computer vision techniques to a practical healthcare workflow, alongside standard business modules for running a clinic end-to-end.

## Author

**Gamal Sayed** — Data Engineer
[LinkedIn](https://linkedin.com/in/1gamal-sayed) · gamal.sayedahmedmuhammed@gmail.com
