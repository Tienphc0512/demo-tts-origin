# Deploy Carnivorous Green House

![Carnivorous Green House](./main/static/index_image.png)

## Features

 - user_service (python-port 5001)

 - plant_service (python-port 5002)

 - simulation_service (python-port 5003)

 - websocket_service (python-port 5004)

 - bug_service (python-port 5010)

 - main (python-port 5000)
 
 
## Requires

 - Containerzed for all services

 - Deploying "Green House" to server use docker compose

 - Create CI/CD for each service 

## Architecture & Technologies

 - Microservices Architecture

 - Docker & Docker Compose

 - GitLab CI/CD

 - GitLab Runner (Self-hosted)

 - GitLab Container Registry

 - Google Cloud Platform (GCP – đã từng sử dụng để triển khai và test)

## CI/CD Flow

 - Developer push code lên GitLab repository

 - GitLab CI trigger pipeline

 - GitLab Runner (self-hosted) thực hiện:

 - Build Docker image cho từng service

 - Push image lên GitLab Container Registry

 - Deploy ứng dụng lên server thông qua Docker Compose

 - Các container được restart và chạy version mới

## Kết quả triển khai

### Containers đang chạy
![docker-ps](./result/docker-ps.jpg)

### Response từ main_app/signup, /login, /dashboard
![curl-main-app](./result/signup.jpg)
![curl-main-app](./result/login.jpg)
![curl-main-app](./result/dashboard.jpg)

### Pipeline CI/CD
![pipeline-success](./result/deployjob.jpg)

### Hình ảnh web 
![deploy-success](./result/main.jpg)
![deploy-success](./result/loginweb.jpg)
![deploy-success](./result/signupweb.jpg)
![deploy-success](./result/dashboardweb.jpg)

## Tổng kết

* Hoàn thiện hệ thống microservices container hóa

* Xây dựng CI/CD hoàn chỉnh với GitLab Runner

* Sử dụng GitLab Container Registry để quản lý image

* Có kinh nghiệm triển khai trên cả Cloud (GCP) và On-Premise

* Đảm bảo hệ thống deploy tự động, ổn định và dễ mở rộng