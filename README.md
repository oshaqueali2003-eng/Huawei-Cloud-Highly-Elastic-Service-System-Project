# Huawei-Cloud-Highly-Elastic-Service-System-Project
Deployed a distributed, highly elastic service system on Huawei Cloud using ELB and Auto Scaling for a Discuz! Forum application.

# Huawei Cloud: Highly Elastic Service System Lab

## 📌 Project Overview
This repository contains the complete implementation of the Highly Elastic Service System lab on Huawei Cloud, deployed in the AP-Singapore region. The primary objective was to design and deploy a distributed, highly elastic, and self-healing service system. The environment hosts a live Discuz! Forum web application, which relies on Elastic Load Balance (ELB) to distribute incoming traffic and Auto Scaling (AS) to dynamically adjust compute and bandwidth resources based on real-time demand.

## 🏗️ Architecture Diagram
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/b88f9aa0-da74-426e-a4c8-cdd94a6b97b1" />


## 🌐 Network Design and Security Boundaries
The entire architecture is built within a custom Virtual Private Cloud (VPC) named `vpc-primary`. To ensure strict isolation and security, the network is divided into separate subnets, with the web tier deployed in `subnet-web`. Security is enforced using dedicated Security Groups (`sg-web`) that allow HTTP traffic (Port 80) from the internet and SSH (Port 22) for administrative access. The Auto Scaling Group is configured to launch instances within `subnet-web` across multiple Availability Zones, ensuring high availability and fault tolerance.
<img width="770" height="275" alt="Screenshot 2026-12-15 154508" src="https://github.com/user-attachments/assets/cdf0a7c3-e9b5-4cd7-a4d9-cf008ef68171" />
<img width="770" height="296" alt="Screenshot 2026-12-15 154601" src="https://github.com/user-attachments/assets/935a857d-f847-4b5c-8d7d-d855c31f872c" />
<img width="767" height="278" alt="Screenshot 2026-12-15 154626" src="https://github.com/user-attachments/assets/37127767-ee42-44f7-bac4-28434147854f" />


## 🚦 Key Implementations & Step-by-Step Configuration

### Step 1: Basic Environment Configuration
The first step was to provision the foundational networking and compute resources. I created the `vpc-primary` VPC and configured the necessary subnets. After that, I created the Security Group (`sg-web`) and attached it to the web subnet. I then deployed a base ECS instance (`ecs-web`) and installed the Discuz! Forum application on it, which would later serve as the template for Auto Scaling.


### Step 2: Configuring Elastic Load Balance (ELB)
To distribute incoming traffic across multiple backend servers, I created a Shared Elastic Load Balancer (`elb-web`). I configured a Backend Server Group (`server_group-web`) to forward traffic to backend instances on Port 80. The ELB continuously monitors the health of the backend instances and automatically routes traffic away from unhealthy instances.
<img width="1260" height="634" alt="image" src="https://github.com/user-attachments/assets/8e3d00f6-4c67-469d-b571-4daa611f184c" />

### Step 3: Auto Scaling for Compute Resource Scaling
To ensure the system can automatically scale out during high traffic and scale in during low traffic, I configured Auto Scaling. First, I created an AS Configuration (`as-config-web`) using a custom image (`ecs-web-img`) and the `s7n.large.2` instance type. Then, I created an AS Group (`as-group-web`) with a minimum of 1 instance, a maximum of 5 instances, and an expected capacity of 5 instances. The AS Group was configured to use ELB health checks with 5-minute intervals and a 600-second grace period.
<img width="1430" height="618" alt="image" src="https://github.com/user-attachments/assets/d8519ebf-571d-437b-a237-d9c3c2c7b909" />

### Step 4: Using Auto Scaling for Bandwidth Scaling
In addition to compute scaling, I also configured Auto Scaling for bandwidth scaling. This ensures that the network bandwidth automatically adjusts based on the traffic demand, preventing bottlenecks during peak loads.

### Step 5: Scaling Policies and Notifications
I created an AS Policy (`as-policy-web`) to trigger scale-out when CPU Usage exceeds 70% for 2 consecutive periods (5-minute intervals) and scale-in when CPU Usage drops below 30%. A Cooldown Period of 300 seconds was configured to allow recent scaling actions to settle. Additionally, I configured Simple Message Notification (SMN) with the topic `test` to receive notifications for instance addition and removal success/failure events.
<img width="1356" height="606" alt="image" src="https://github.com/user-attachments/assets/9437ccb1-f22b-4d11-8e3c-d0dccdcff3c7" />

### Step 6: Web Server & Application Deployment
The web server (`ecs-web`) was deployed on a CentOS 7.9 ECS instance. I installed the Apache web server and deployed the Discuz! Forum application. With the ELB and Auto Scaling successfully integrated, the forum was publicly accessible via the Elastic IP (`http://124.243.169.250/forum.php`).
<img width="1454" height="676" alt="image" src="https://github.com/user-attachments/assets/53fd06e7-2628-4d76-b031-9257a6ef42fc" />

## 🧪 Verification & Connectivity Tests
To validate the architecture, several tests were conducted and documented:

1.  **ELB Verification:** Confirmed that the ELB (`elb-web`) was running and distributing traffic correctly.
2.  **AS Group Verification:** Confirmed that the AS Group (`as-group-web`) had 5 expected instances, all healthy.
3.  **Scaling Action Verification:** Verified that scaling actions were triggered both manually and automatically.
4.  **Application Access:** Accessed the Discuz! Forum via the public IP and verified that the application loaded successfully.

## 🧹 Cleanup Steps
After completing the lab and capturing the necessary evidence, all resources were properly released to avoid unnecessary billing:
1.  Deleted the AS Group and AS Configuration.
2.  Deleted the ELB and Backend Server Group.
3.  Terminated the ECS instance (`ecs-web`).
4.  Released the Elastic IP.
5.  Deleted the VPC and Security Groups.

## 👨‍💻 Author
**Oshaque Ali**
- Cloud & DevOps Enthusiast
- GitHub: [oshaqueali2003-eng](https://github.com/oshaqueali2003-eng)
