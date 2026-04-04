# 🌐 Project 5 – Custom Domain & HTTPS Deployment (AWS EC2 + Nginx)

![AWS](https://img.shields.io/badge/AWS-EC2-orange?logo=amazon-aws&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Reverse%20Proxy-green?logo=nginx&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-App-green?logo=node.js&logoColor=white)
![PM2](https://img.shields.io/badge/PM2-Process%20Manager-blue)
![SSL](https://img.shields.io/badge/SSL-Let's%20Encrypt-blue?logo=letsencrypt&logoColor=white)
![HTTPS](https://img.shields.io/badge/HTTPS-Secure-brightgreen)
![Domain](https://img.shields.io/badge/Domain-Namecheap-red)

---

## 📌 Overview
This project demonstrates how to deploy a production-ready web application using a custom domain name with HTTPS security on AWS.

The application is hosted on an AWS EC2 instance, served via Nginx, and secured with a Let’s Encrypt SSL certificate.

---

## 🚀 Live Demo
🔗 https://ikecloud.tech

---

## 🏗️ Architecture

- AWS EC2 (Amazon Linux) – Hosting the application  
- Elastic IP – Static public IP  
- Namecheap DNS – Domain routing  
- Nginx – Reverse proxy  
- Node.js (PM2) – Application runtime  
- Let’s Encrypt (Certbot) – SSL certificate  

---

## ⚙️ What I Built

- Configured custom domain (ikecloud.tech)  
- Linked domain to EC2 using A records  
- Attached Elastic IP for stability  
- Set up Nginx reverse proxy  
- Installed SSL certificate (HTTPS)  
- Configured HTTP → HTTPS redirect  
- Deployed Node.js app using PM2  

---

## 🔐 Security Features

- HTTPS encryption (padlock enabled)  
- Let’s Encrypt SSL certificate  
- Secure traffic via Nginx  
- Automatic HTTP to HTTPS redirection  

---

## 📸 Screenshots

Include the following:

- Live website with HTTPS
- <img width="970" height="651" alt="image" src="https://github.com/user-attachments/assets/96d51000-297f-4a7b-876a-a5812a9924f8" />

- HTTP to HTTPS redirect (terminal output)
- <img width="673" height="192" alt="image" src="https://github.com/user-attachments/assets/ae060a58-fb3d-4fda-91a9-c0ae2b62460d" />

- Nginx running status
- <img width="1584" height="422" alt="image" src="https://github.com/user-attachments/assets/2f20533d-0a30-4bbc-a7c0-ded5e5ecab61" />

- Port 80 and 443 listening
- <img width="1596" height="101" alt="image" src="https://github.com/user-attachments/assets/f5a1717a-47df-43c1-8453-f243c0e5fdf8" />

- <img width="1577" height="56" alt="image" src="https://github.com/user-attachments/assets/b302fb4f-e86e-4843-b541-1b60256703db" />

- Namecheap DNS configuration
- <img width="1569" height="330" alt="image" src="https://github.com/user-attachments/assets/beab06f9-46bc-437e-9d58-373bdcef4385" />

- Elastic IP attached to EC2
- <img width="1585" height="490" alt="image" src="https://github.com/user-attachments/assets/1ae664b1-12e8-4900-9174-adcddbdee092" />


## Generate SSL Certificate
sudo certbot --nginx -d ikecloud.tech -d www.ikecloud.tech

## Test Nginx
sudo nginx -t

## Restart Nginx
sudo systemctl restart nginx

## Check HTTPS Port
sudo ss -tulpn | grep :443

## 🌍 DNS Configuration
Type	Host	Value
A Record	@	Elastic IP
A Record	www	Elastic IP

## 🎯 Key Learning Outcomes
DNS and domain routing
Nginx reverse proxy setup
SSL/HTTPS configuration
Cloud deployment best practices
Production-ready infrastructure

## 📈 Project Outcome

Successfully deployed a secure, production-style web application accessible via a custom domain using HTTPS.

## 👤 Author

Kingsley Evans
Cloud & DevOps Engineer (In Progress)

---

## 🛠️ Key Commands Used

### Install Certbot
```bash
sudo dnf install certbot python3-certbot-nginx -y
