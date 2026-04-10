\# AWS VPC 3-Tier Architecture Project



\## 📌 Overview

This project demonstrates how to design a secure and scalable AWS VPC architecture with public and private subnets.



The architecture simulates a real-world scenario where:

\- A web server is deployed in a public subnet

\- A database server is isolated in a private subnet

\- Secure communication is enforced using security groups



\---



\## 🏗️ Architecture

!\[Architecture](diagram.png)



\---



\## ⚙️ Components



\### 🌐 VPC

\- CIDR: 10.10.0.0/16



\### 📡 Public Subnet

\- CIDR: 10.10.0.0/24

\- Hosts the Web Server

\- Connected to Internet Gateway



\### 🔒 Private Subnet

\- CIDR: 10.10.2.0/24

\- Hosts the Database Server

\- No direct internet access



\---



\## 🔐 Security



\### Web Server Security Group

\- Allows HTTP/HTTPS from the internet

\- Allows outbound traffic to DB server



\### DB Server Security Group

\- Allows traffic ONLY from Web Server

\- No public access



\---



\## 🔄 Traffic Flow

1\. User accesses web server via Internet

2\. Web server processes request

3\. Web server communicates securely with DB server

4\. DB server sends response back to web server



\---



\## 🧠 What I Learned

\- VPC design and subnetting

\- Public vs Private subnet architecture

\- Security Groups configuration

\- Secure communication between services

