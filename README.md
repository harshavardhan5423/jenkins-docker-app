# Jenkins Docker Pipeline Project 🚀

This project demonstrates how to automate the build, test, and deployment process of a simple Node.js application using **Jenkins** and **Docker**.

## 🛠 Tech Stack

- Node.js + Express
- Mocha (Testing)
- Docker
- Jenkins

---

## 📁 Project Structure

jenkins-docker-app/
├── app.js
├── Dockerfile
├── Jenkinsfile
├── package.json
├── README.md
└── test/
└── test.js

---

## ⚙️ Features

- Automatically builds a Docker image for the Node.js app
- Runs Mocha test cases
- Deploys the app in a Docker container
- Jenkins pipeline triggered on code changes (via Git)

---

## 🚀 How to Use

### 1. Clone the Repository

```bash
git clone https://github.com/harshavardhan5423/jenkins-docker-app.git
cd jenkins-docker-app
2. Install Dependencies
npm install
3. Run Locally
node app.js
🧪 Run Tests
npm test
🐳 Docker Build and Run
docker build -t jenkins-docker-app .
docker run -d -p 3000:3000 jenkins-docker-app
🤖 Jenkins CI/CD Pipeline
Steps Automated in Jenkinsfile:
Checkout code from GitHub
Build Docker image
Install dependencies
Run Mocha tests
Run the container on port 3000
Make sure Jenkins has Docker access and required plugins installed.
📬 Contact
For any issues or improvements, feel free to raise a PR or issue on this repo.
Happy Automating 🚀

---

After saving the file, run:

```bash
git add README.md
git commit -m "Add project README"
git push origin main
