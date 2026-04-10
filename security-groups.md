\# 🔐 Security Groups Configuration

This document explains the security group rules used to secure the AWS VPC architecture.

____________________________________________________________

\## 🖥️ Web Server Security Group

\### Purpose

Allows users from the internet to access the web server while controlling outbound traffic.

\### Inbound Rules

| Type | Protocol | Port | Source       | Description              |
|------|----------|------|--------------|--------------------------|
| HTTP | TCP      | 80   | 0.0.0.0/0    | Allow web traffic        |

\### Outbound Rules

| Type       | Protocol | Port | Destination         | Description                |
|------------|----------|------|---------------------|----------------------------|
| Custom TCP | TCP      | 3306 | DB Security Group   | Connect to database server |
| All traffic| All      | All  | 0.0.0.0/0           |

____________________________________________________________

\## 🗄️ Database Server Security Group

\### Purpose

Restricts database access so that only the web server can communicate with it.

\### Inbound Rules

| Type       | Protocol | Port | Source               | Description                     |
|------------|----------|------|----------------------|---------------------------------|
| MySQL/Aurora | TCP    | 3306 | Web Server SG        | Allow DB access from web server |

\### Outbound Rules
| Type | Protocol | Port | Destination| Description         |
|------|----------|------|------------|---------------------|
| ALL  | ALL      | ALL  | 0.0.0.0/0  | Default outbound    |

____________________________________________________________

\## 🔒 Key Security Principles Applied

\- \*\*Least Privilege\*\*  

Only required ports are open.


\- \*\*No Public DB Access\*\*  

Database is not exposed to the internet.


\- \*\*Security Group Referencing\*\*  

DB only accepts traffic from Web Server SG (not IPs).


\- \*\*Layered Security\*\*  

Public subnet (web) + private subnet (DB)


