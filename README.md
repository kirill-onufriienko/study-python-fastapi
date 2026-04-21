# FastAPI Image Processing API

A FastAPI-based backend project with user authentication, database integration, file upload, and basic image processing features.

## Overview

This project provides an API for user authentication and image processing.  
Authorized users can upload images and apply simple transformations such as resizing, grayscale conversion, flipping, and format conversion.

The project is built with FastAPI and uses a database for storing user data.

## Features

- User registration and authentication
- Database integration
- Protected routes for authenticated users
- Image upload
- Image resizing
- Grayscale conversion
- Horizontal and vertical flip
- Image format conversion
- File storage by user

## Tech Stack

- FastAPI
- FastAPI Users
- SQLAlchemy
- SQLite / PostgreSQL
- Uvicorn
- Pillow
- Python Dotenv

## Project Structure

```text
fast-api/
│
├── app/
│   ├── app.py
│   ├── db.py
│   ├── users.py
│   ├── schemas.py
│   ├── utils.py
│   └── files.py
│
├── uploads/
├── main.py
├── requirements.txt
├── .env
└── .gitignore
```
## Installation

Clone the repository:

```bash
git clone https://github.com/kirill-onufriienko/fast-api.git
cd fast-api
```
Create and activate a virtual environment:

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```
### Linux / macOS
```bash
python3 -m venv .venv
source .venv/bin/activate
```

## Run the Project
```bash
python main.py
```
## Authentication

This project uses FastAPI Users for authentication.

Typical auth flow:

- Register a new user
- Log in
- Get an access token
- Use the token to access protected endpoints

## Main Endpoints

### Auth

- `POST /auth/register`
- `POST /auth/jwt/login`
- `POST /auth/jwt/logout`

### Users

- `GET /users/me`
- `GET /users/{id}`
- `PATCH /users/{id}`

### Files

- `POST /files/upload/`

## Image Processing Options

When uploading an image, the following processing options are supported:

- `resize` — resize image using format like `300x300`
- `grayscale` — convert image to grayscale
- `flip` — flip image:
  - `horizontal`
  - `vertical`
- `convert_to` — convert image format:
  - `png`
  - `jpg`
  - `jpeg`
  - `webp`

## Example Upload Request

Example using multipart form data:

- `file` → image file
- `resize` → `300x300`
- `grayscale` → `true`
- `flip` → `horizontal`
- `convert_to` → `png`

## Example Response

```json
{
  "filename": "example.png",
  "location": "uploads/user_id/example.png"
}

## Notes

- Uploaded files are stored in the `uploads/` directory.
- Files are separated by user ID.
- Sensitive files such as `.env`, database files, and virtual environments should not be committed to GitHub.
