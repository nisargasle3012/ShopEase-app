# ⭐ ShopEase — E-Commerce Catalog, Search & Order Portal

A production-ready full-stack e-commerce platform featuring advanced search, customer/admin workflows, cart & buy-now flows, and cloud-native deployment with observability.

---

## 🚀 Features

- **Responsive React Frontend** with customer & admin dashboards  
- **Product browsing**, category-based filtering, and detail pages (PDP)  
- **Cart**, **Buy Now**, and complete **Order Management**  
- **Secure JWT Authentication** for customers and admins  
- **Indexed Search with OpenSearch** (full-text search + category filters)  
- **Relevance-ranked results** + dynamic PLP/PDP recommendations  
- **Dockerized frontend and backend** for portable deployments  
- **AWS ECS Deployment** with load balancing and zero-downtime updates  
- **GitHub Actions CI/CD** for automated testing & deployment  
- **Prometheus + Grafana Monitoring** for real-time observability and logs  

---

## 🛠 Tech Stack

### **Frontend**
- React  
- Axios  
- React Router  
- Docker  

### **Backend**
- Node.js  
- Express.js  
- JWT Authentication  
- MongoDB + Mongoose  
- Docker  

### **Search Engine**
- OpenSearch (open-source Elasticsearch alternative)  
- Full-text search  
- Category filters  
- Relevance scoring  

### **DevOps & Deployment**
- Docker & Docker Compose  
- AWS ECS (Fargate/EC2)  
- AWS ECR  
- GitHub Actions CI/CD  
- Application Load Balancer (ALB)  
- Prometheus & Grafana  
- CloudWatch Logs  

---

## 📦 Project Architecture

shopease/
│
├── frontend/ # React UI for customers & admins
├── backend/ # Node.js + Express APIs
├── opensearch/ # OpenSearch config (optional docker setup)
├── docker/ # Dockerfiles for services
├── .github/workflows # CI/CD pipeline (GitHub Actions)
└── infra/ # AWS ECS task definitions & configs


---

## 🔐 Authentication

- JWT-based login  
- Role-based access  
  - **Customer:** Browse, cart, buy, order history  
  - **Admin:** Add products, update catalog, view orders  

---

## 🔍 Search Features

Powered by **OpenSearch**:

- Full-text search (title, description)  
- Category filters  
- Relevance scoring & ranking  
- Similar product recommendations (PDP)  
- Fast, efficient PLP performance  

---

## 🛒 E-Commerce Workflows

### **Customer Features**
- View products  
- Add to Cart  
- Buy Now (direct checkout)  
- Place Orders  
- View order status/history  

### **Admin Features**
- Add/update products  
- Manage inventory  
- View all orders  

---
