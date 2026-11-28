# 🚀 Infrastructure Monitoring | Nagios & Zabbix

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/DevOps-Infrastructure%20Monitoring-blue?style=for-the-badge&logo=linux](https://img.shields.io/badge/DevOps-Infrastructure%20Monitoring-blue?style=for-the-badge\&logo=linux)" />
&#x20; \<img src="[https://img.shields.io/badge/Nagios-Monitoring-000000?style=for-the-badge&logo=nagios](https://img.shields.io/badge/Nagios-Monitoring-000000?style=for-the-badge\&logo=nagios)" />
&#x20; \<img src="[https://img.shields.io/badge/Zabbix-Monitoring-red?style=for-the-badge&logo=zabbix](https://img.shields.io/badge/Zabbix-Monitoring-red?style=for-the-badge\&logo=zabbix)" />
&#x20; \<img src="[https://img.shields.io/badge/Linux-CentOS%20%7C%20Ubuntu-orange?style=for-the-badge&logo=linux](https://img.shields.io/badge/Linux-CentOS%20%7C%20Ubuntu-orange?style=for-the-badge\&logo=linux)" />
\</p>

\<p align="center">
&#x20; \<b>Centralized Monitoring | Proactive Infrastructure Management | Multi-Tier Architecture\</b>
\</p>

---

## 📌 Project Overview

A comprehensive, hands-on DevOps project focused on building and configuring a centralized infrastructure monitoring system using **Nagios and Zabbix**.

The project demonstrates how to design and implement a monitoring architecture where Nagios and Zabbix servers monitor multiple virtual machines within a multi-tier application environment.

The monitoring infrastructure provides centralized visibility into server health, application availability, system resources, and critical services.

### 🎯 Project Objectives

- Transition from reactive to proactive infrastructure management.
- Centralize infrastructure monitoring and system visibility.
- Detect service failures and infrastructure issues in real time.
- Monitor CPU, memory, disk utilization, and system performance.
- Identify potential problems before they cause application downtime.
- Improve the availability and stability of critical application services.

---

## 🏗️ Monitoring Architecture

The infrastructure consists of centralized Nagios and Zabbix monitoring platforms connected to multiple Linux virtual machines.

### Architecture Diagram

```mermaid
flowchart TB
    A["Infrastructure Monitoring Environment"]

    A --> N["Nagios Server"]
    A --> Z["Zabbix Server"]

    Z --> DB[("MySQL / MariaDB")]
    Z --> WEB["Zabbix Web Frontend"]

    N --> V["Multi-Tier VProfile Environment"]
    Z --> V

    V --> APP["app01 - Apache Tomcat"]
    V --> WEB01["web01 - Nginx"]
    V --> DB01["db01 - MariaDB"]
    V --> MC["mc01 - Memcached"]
    V --> MAV["mav01"]
    V --> RMQ["rmq01 - RabbitMQ"]

    APP --> AG["Zabbix Agents"]
    WEB01 --> AG
    DB01 --> AG
    MC --> AG
    MAV --> AG
    RMQ --> AG
```

\<p align="center">
&#x20; \<b>Centralized monitoring architecture using Nagios and Zabbix\</b>
\</p>

---

## 🖥️ Infrastructure Environment

The monitoring solution covers the following virtual machines:

| Hostname | Monitored Service | Purpose                 |
| -------- | ----------------- | ----------------------- |
| `app01`  | Apache Tomcat     | Java Application Server |
| `web01`  | Nginx             | Web Server              |
| `db01`   | MariaDB           | Database Server         |
| `mc01`   | Memcached         | Caching Service         |
| `mav01`  | To be configured  | Supporting VM           |
| `rmq01`  | RabbitMQ          | Message Broker          |

### Monitoring Platforms

| Component       | Description                            |
| --------------- | -------------------------------------- |
| Nagios Server   | Infrastructure and service monitoring  |
| Zabbix Server   | Centralized infrastructure monitoring  |
| Zabbix Frontend | Web-based monitoring and visualization |
| MySQL / MariaDB | Zabbix monitoring database             |
| Zabbix Agents   | Active and passive monitoring checks   |

---

## 🛠️ Technology Stack

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge\&logo=linux\&logoColor=black)" />
&#x20; \<img src="[https://img.shields.io/badge/CentOS-932279?style=for-the-badge&logo=centos&logoColor=white](https://img.shields.io/badge/CentOS-932279?style=for-the-badge\&logo=centos\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge\&logo=ubuntu\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Nagios-000000?style=for-the-badge&logo=nagios&logoColor=white](https://img.shields.io/badge/Nagios-000000?style=for-the-badge\&logo=nagios\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Zabbix-D40000?style=for-the-badge&logo=zabbix&logoColor=white](https://img.shields.io/badge/Zabbix-D40000?style=for-the-badge\&logo=zabbix\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge\&logo=mysql\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge\&logo=mariadb\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white](https://img.shields.io/badge/Nginx-009639?style=for-the-badge\&logo=nginx\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Apache%20Tomcat-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black](https://img.shields.io/badge/Apache%20Tomcat-F8DC75?style=for-the-badge\&logo=apachetomcat\&logoColor=black)" />
&#x20; \<img src="[https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge\&logo=rabbitmq\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Vagrant-1868F2?style=for-the-badge&logo=vagrant&logoColor=white](https://img.shields.io/badge/Vagrant-1868F2?style=for-the-badge\&logo=vagrant\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge\&logo=virtualbox\&logoColor=white)" />
\</p>

---

## 📋 Prerequisites

Before implementing the monitoring solution, the following components are required:

| Category                    | Requirements                            |
| --------------------------- | --------------------------------------- |
| Monitoring Platform         | Nagios Server and Zabbix Server         |
| Visualization               | Zabbix Web Interface (Frontend)         |
| Monitoring Database         | MySQL / MariaDB                         |
| Data Collection             | Zabbix Agents (Active & Passive Checks) |
| Operating Systems           | CentOS Stream 9 / Ubuntu                |
| Virtualization              | Oracle VirtualBox                       |
| Infrastructure Provisioning | Vagrant                                 |
| Application Environment     | Multi-Tier VProfile Project             |

---

## 🔍 Monitoring Capabilities

The project focuses on monitoring critical infrastructure and application services.

### System Monitoring

- CPU utilization
- Memory consumption
- Disk space utilization
- Server availability
- Network connectivity
- System resource performance

### Application & Service Monitoring

| Service       | Host  |
| ------------- | ----- |
| Nginx         | web01 |
| Apache Tomcat | app01 |
| MariaDB       | db01  |
| Memcached     | mc01  |
| RabbitMQ      | rmq01 |

### Alerting & Notifications

- Service availability checks.
- Host and service failure detection.
- Resource utilization monitoring.
- Threshold-based alerts.
- Early identification of infrastructure issues.

---

## ⚙️ Project Implementation

The project follows a structured infrastructure deployment and monitoring workflow:

1. **Infrastructure Provisioning** – Build the multi-tier VProfile environment using Vagrant and Oracle VirtualBox.
2. **Linux Configuration** – Prepare and configure the required Linux virtual machines.
3. **Nagios Deployment** – Install and configure the Nagios monitoring server.
4. **Zabbix Deployment** – Install and configure the Zabbix server and frontend.
5. **Database Configuration** – Configure MySQL / MariaDB for Zabbix.
6. **Agent Installation** – Install and configure Zabbix agents on monitored virtual machines.
7. **Service Monitoring** – Configure monitoring checks for critical application services.
8. **Validation & Testing** – Verify host availability, service status, resource metrics, and alerts.

---

## 📸 Screenshots & Documentation

Screenshots will be added here to demonstrate the actual implementation and monitoring results.

### Nagios Monitoring Dashboard

\<p align="center">
&#x20; \<img src="docs/images/nagios-dashboard.png" alt="Nagios Monitoring Dashboard" width="90%" />
\</p>

### Zabbix Monitoring Dashboard

\<p align="center">
&#x20; \<img src="docs/images/zabbix-dashboard.png" alt="Zabbix Monitoring Dashboard" width="90%" />
\</p>

### Infrastructure Monitoring

\<p align="center">
&#x20; \<img src="docs/images/infrastructure-monitoring.png" alt="Infrastructure Monitoring" width="90%" />
\</p>

> **Note:** Replace these image paths with your actual screenshots. Create a `docs/images/` directory in your repository and upload the corresponding images.

---

## 💡 Key Learning Outcomes

Through this project, I gained hands-on experience in:

- Infrastructure monitoring using Nagios and Zabbix.
- Linux server administration and configuration.
- Multi-tier application infrastructure management.
- Zabbix server and agent configuration.
- Active and passive monitoring checks.
- Database integration and configuration.
- Application and service availability monitoring.
- Infrastructure troubleshooting and performance analysis.
- Proactive infrastructure management and alerting.

---

## 🚀 Future Improvements

- Integrate Grafana for advanced monitoring visualization.
- Implement automated infrastructure provisioning.
- Configure centralized alert notifications.
- Integrate monitoring with CI/CD pipelines.
- Extend monitoring to cloud-based infrastructure.

---

## 👨‍💻 Project Focus

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Infrastructure-Management-blue?style=flat-square](https://img.shields.io/badge/Infrastructure-Management-blue?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/Linux-Administration-orange?style=flat-square](https://img.shields.io/badge/Linux-Administration-orange?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/Shell-Scripting-green?style=flat-square](https://img.shields.io/badge/Shell-Scripting-green?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/Multi--Tier-Architecture-purple?style=flat-square](https://img.shields.io/badge/Multi--Tier-Architecture-purple?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/Java-Application%20Deployment-red?style=flat-square](https://img.shields.io/badge/Java-Application%20Deployment-red?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/DevOps-Engineering-blueviolet?style=flat-square](https://img.shields.io/badge/DevOps-Engineering-blueviolet?style=flat-square)" />
\</p>

\<p align="center">   \<b>From Reactive Monitoring to Proactive Infrastructure Management.\</b> \</p>

\<p align="center">   ⭐ If you find this project useful, feel free to star the repository! \</p>
