# DevOps Project

## Project Description
This project is a visually stunning, responsive static HTML web application served via a Node.js Express server. It has been designed with modern web aesthetics in mind, featuring dark mode, glassmorphism UI components, dynamic gradient text, and subtle micro-animations to enhance user engagement. The entire application is containerized using Docker to ensure a continuous delivery process and seamless execution across different environments.

## Steps to Run Docker

1. **Build the Docker Image:**
   Open your terminal in the root directory of the project and run the following command to build the Docker image:
   ```bash
   docker build -t my-app .
   ```

2. **Run the Docker Container:**
   After building the image, start the container and map it to your local port 3000:
   ```bash
   docker run -p 3000:3000 my-app
   ```

3. **Access the Application:**
   Open your web browser and navigate to:
   [http://localhost:3000](http://localhost:3000)

## Output Screenshot

Below is the screenshot showing the web application running successfully:

![Output Screenshot](./screenshot.png)
