# 🛍️ AisleIQ - AI-Driven E-commerce Platform

A modern, full-stack e-commerce platform built with microservices architecture, featuring AI-powered recommendations, real-time inventory management, and seamless user experience.

## 🚀 Live Demo

**Access the platform at: http://localhost:3000**

### Demo Credentials
- **Admin Login**: `admin@example.com` / `AdminPass123!`
- **User Registration**: Create new accounts via the registration form

## 🏗️ Architecture

### Microservices
- **User Service** (Port 8080): Authentication, user management, JWT tokens
- **Product Service** (Port 8081): Product catalog, inventory management, Redis caching
- **Cart Service** (Port 8082): Shopping cart operations, session management
- **Order Service** (Port 8083): Order processing, order history, Kafka integration
- **Payment Service**: Payment processing (Kafka integration)
- **Frontend** (Port 3000): Next.js React application with Mantine UI

### Technology Stack
- **Backend**: Java 21, Spring Boot, Spring Security, Spring Data JPA
- **Frontend**: Next.js 14, React 18, TypeScript, Mantine UI, Tailwind CSS
- **Database**: PostgreSQL with separate databases per service
- **Caching**: Redis for product caching and session management
- **Messaging**: Apache Kafka for asynchronous communication
- **Containerization**: Docker & Docker Compose
- **Authentication**: JWT-based with role-based access control

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Java 21 (for local development)
- Node.js 20+ (for frontend development)

### 1. Clone the Repository
```bash
git clone https://github.com/pranavraj28/AisleIQ.git
cd AisleIQ
```

### 2. Start the Platform
```bash
# Start all services
docker compose up -d

# Check service status
docker compose ps
```

### 3. Access the Application
- **Frontend**: http://localhost:3000
- **API Documentation**: Available at each service port

## 📱 Features

### 🛒 Customer Features
- **User Registration & Authentication**: Secure JWT-based auth
- **Product Browsing**: Beautiful product catalog with search and filters
- **Shopping Cart**: Add/remove items, quantity management
- **Order Placement**: Complete checkout flow with order tracking
- **Order History**: View past orders and their status
- **Responsive Design**: Mobile-first, works on all devices

### 👨‍💼 Admin Features
- **Product Management**: Create, update, delete products
- **Inventory Control**: Real-time stock management
- **User Management**: Admin dashboard for user oversight
- **Order Management**: Process and track orders

### 🔧 Technical Features
- **Microservices Architecture**: Scalable, maintainable service separation
- **Redis Caching**: Fast product loading and session management
- **Kafka Messaging**: Asynchronous communication between services
- **JWT Security**: Secure authentication and authorization
- **Database Per Service**: Data isolation and service independence
- **Docker Containerization**: Easy deployment and scaling

## 🏃‍♂️ Development

### Backend Development
```bash
# Build individual services
mvn clean package -f product-service/pom.xml
mvn clean package -f user-service/pom.xml
mvn clean package -f cart-service/pom.xml
mvn clean package -f order-service/pom.xml
mvn clean package -f payment-service/pom.xml
```

### Frontend Development
```bash
cd frontend
npm install
npm run dev
```

### Database Setup
The platform automatically creates and seeds the databases on first run:
- `user_service_db` - User accounts and authentication
- `product_service_db` - Product catalog and inventory
- `cart_service_db` - Shopping cart data
- `order_service_db` - Order history and tracking

## 🐳 Docker Services

| Service | Port | Description |
|---------|------|-------------|
| Frontend | 3000 | Next.js React application |
| User Service | 8080 | Authentication & user management |
| Product Service | 8081 | Product catalog & inventory |
| Cart Service | 8082 | Shopping cart operations |
| Order Service | 8083 | Order processing & history |
| PostgreSQL | 5432 | Primary database |
| Redis | 6379 | Caching & session storage |
| Kafka | 9092-9093 | Message streaming |
| Zookeeper | 2181 | Kafka coordination |

## 🔐 Security

- **JWT Authentication**: Secure token-based authentication
- **Role-Based Access Control**: Admin and user role separation
- **CORS Configuration**: Proper cross-origin request handling
- **Input Validation**: Comprehensive data validation
- **SQL Injection Protection**: JPA/Hibernate ORM protection

## 📊 API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration

### Products
- `GET /api/products` - List all products
- `POST /api/products` - Create product (Admin only)
- `PUT /api/products/{id}` - Update product (Admin only)
- `DELETE /api/products/{id}` - Delete product (Admin only)
- `POST /api/products/{id}/reserve` - Reserve stock

### Cart
- `GET /api/cart` - Get user cart
- `POST /api/cart` - Add item to cart
- `PUT /api/cart` - Update cart item
- `DELETE /api/cart/{productId}` - Remove item from cart
- `DELETE /api/cart/clear` - Clear entire cart

### Orders
- `POST /api/orders` - Place new order
- `GET /api/orders/my` - Get user order history

## 🚀 Deployment

### Local Deployment
```bash
# Start all services
docker compose up -d

# View logs
docker compose logs -f

# Stop services
docker compose down
```

### Production Deployment
1. Set environment variables for production
2. Configure database connections
3. Set up proper JWT secrets
4. Deploy using Docker Compose or Kubernetes

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Pranav Raj**
- GitHub: [@pranavraj28](https://github.com/pranavraj28)
- Portfolio: [View Portfolio](https://github.com/pranavraj28)

## 🙏 Acknowledgments

- Spring Boot team for the excellent framework
- Next.js team for the amazing React framework
- Mantine team for the beautiful UI components
- Docker team for containerization technology

---

**Built with ❤️ for modern e-commerce**