# cloud-native-multi-tier-java-web-application
This project demonstrates building and deploying a multi-tier Java web application using AWS cloud services. It highlights the design of a cloud-native architecture that leverages AWS managed services (such as RDS, EC2, S3, and Elastic Load Balancer) to achieve scalability, high availability, and security.


<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/4dc2c050-6ad4-4a6d-bc09-67ec783733de" />


# Architecture Design

This is a classic three-tier architecture:

Presentation Layer (Web App Frontend): Autoscaling EC2 instances running Tomcat.

Application Layer (Service Backend): Consists of RabbitMQ, MySQL, and Memcached instances.

Data Layer (Database and Caching): MySQL for persistence and Memcached for caching.


# Goals of project 

Build applications designed for the cloud → not just migrated, but architected to take advantage of scalability, resilience, and automation.

Improve scalability → applications can automatically scale up or down depending on demand.

Increase reliability → ensure the system continues working even if one service or component fails.

Enable faster delivery → through CI/CD pipelines, containerization, and automated deployments.

Ensure portability → applications can run on any cloud provider (AWS, GCP, Azure) or on-premises Kubernetes cluster.

Optimize costs → use only the resources required at the moment (pay-as-you-go model).

Support modern architectures → such as microservices, where each service is independent and easier to update or scale.

Enhance observability and security → integrate monitoring, logging, and security best practices.


<img width="1155" height="709" alt="image" src="https://github.com/user-attachments/assets/0b6d6afb-fa16-4aa2-940b-9f9851bc4049" />


<img width="1153" height="621" alt="image" src="https://github.com/user-attachments/assets/f8e24e4a-c70b-483f-9b7b-9c6d2440e2c6" />


<img width="1168" height="743" alt="image" src="https://github.com/user-attachments/assets/f9f57693-ea07-4b2e-b45d-4ab5def0c9c3" />


<img width="1182" height="692" alt="image" src="https://github.com/user-attachments/assets/a5a6687a-8d7a-4000-888e-c3a3e5dc87ba" />


<img width="1206" height="719" alt="image" src="https://github.com/user-attachments/assets/105af3f6-c7b0-4a43-aa35-cb320306fe73" />


<img width="1211" height="541" alt="image" src="https://github.com/user-attachments/assets/bdafadee-941d-43ff-b1ad-ae82c4be744a" />




mysql
→ This starts the MySQL client (the program used to connect to and work with a MySQL database).

-h testdatabase.cl8iqwwc6jss.eu-west-1.rds.amazonaws.com
→ The host (server address) where the database is running.

In this case, it’s an AWS RDS instance.

-u admin
→ The username for the database login (admin).

-padmin123
→ The password for the user.

Here it’s written directly (admin123).
⚠️ More secure would be to use just -p (without the password) → then MySQL will ask you to type it.

accounts
→ The name of the database you want to work with.

< src/main/resources/db_backub.sql
→ This tells MySQL: “Instead of reading commands from the keyboard, read them from this file.”

The file db_backub.sql contains SQL commands (like CREATE TABLE, INSERT INTO etc.).

MySQL will execute all of them on the accounts database.
<img width="1400" height="666" alt="image" src="https://github.com/user-attachments/assets/83ab4745-811f-4445-9965-eacdee999db0" />

<img width="1389" height="632" alt="image" src="https://github.com/user-attachments/assets/fcac2d79-a777-40c5-a11e-1599163b1ce8" />

<img width="981" height="619" alt="image" src="https://github.com/user-attachments/assets/a7153072-0924-43d1-b765-c500e6d608e4" />

