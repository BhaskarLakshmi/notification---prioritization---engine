# Notification Prioritization Engine

## Overview
This project implements a Notification Prioritization Engine that classifies notifications into:
- Now
- Later
- Never

## Features
- Duplicate prevention
- Alert fatigue control (max 5 per hour)
- Expiry handling
- Explainable decision logging

## Decision Logic
- Urgent notifications → Sent Now
- Too many notifications → Deferred (Later)
- Expired notifications → Suppressed (Never)
- Duplicate notifications → Suppressed (Never)

## Tech Used
- Python
- Google Colab

## Author
Bhaskar Lakshmi
