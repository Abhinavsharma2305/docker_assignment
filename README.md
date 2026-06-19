# Dockerized Python Application
## Description
This project demonstrates a simple Dockerized Python application using the official Python 3.12 Slim image.
The application prints:
Python Version
Current Date and Time
## Project Structure
docker-assignment
app.py
Dockerfile
requirements.txt
README.md
Docker output.png
## Python Script
The Python script displays:
Current Python Version
Current Date and Time
## Docker Image Used
python:3.12-slim
## Build the Docker Image
Open a terminal in the project directory and run:
docker build -t python-version-app .
## Run the Docker Container
docker run python-version-app
## Sample Output
Python Version: 3.12.x
Current Date and Time: 2026-06-19 12:16:00.483980
## Screenshot
A screenshot of the successful Docker container execution is included in this repository:
Docker output.png
## Author
Abhinav Sharma