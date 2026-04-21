# EXP9 - Docker + CI/CD + AWS

Name: Lakshay
UID: 24BCF10051

Includes:
3.2.1 Docker React App
3.2.2 GitHub Actions CI/CD
3.2.3 AWS Terraform Deployment

Run React locally:
npm install
npm start

Build Docker:
docker build -t exp9 .
docker run -p 8080:80 exp9
