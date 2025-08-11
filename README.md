Node.js App Inside Docker
Project Overview
A simple Node.js application running inside a Docker containerز

Main Files
app.js: Node.js application code

Dockerfile: Docker image build file

How to Run
1. Run the app without Docker
Make sure Node.js is installed on your machine.

Open the terminal in the project folder.

Run the command:
node app.js
Open your browser and go to: http://localhost:3000


2. Run the app using Docker
Open the terminal in the project folder.

Build the Docker image:
docker build -t my-node-app .

Run the container:
docker run -p 3000:3000 my-node-app

Open your browser and go to: http://localhost:3000
