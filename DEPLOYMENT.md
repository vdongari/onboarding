# Deployment Guide

## Quick Start

### Prerequisites
- Java 17+
- Node.js 16+
- PostgreSQL 12+
- Maven 3.6+

### 1. Database Setup
```bash
# Create database
createdb onboarding_db

# Or using psql
psql -c "CREATE DATABASE onboarding_db;"
```

### 2. Backend Setup
```bash
cd backend
mvn clean install
mvn spring-boot:run
```

### 3. Frontend Setup
```bash
cd frontend
npm install
npm start
```

### 4. Access the Application
- Frontend: http://localhost:3000
- Backend API: http://localhost:8080
- Admin Panel: http://localhost:3000/admin
- Data Table: http://localhost:3000/data

## Production Deployment

### Backend (Spring Boot)
1. Build JAR:
```bash
cd backend
mvn clean package -DskipTests
```

2. Run JAR:
```bash
java -jar target/onboarding-flow-0.0.1-SNAPSHOT.jar
```

### Frontend (React)
1. Build production bundle:
```bash
cd frontend
npm run build
```

2. Serve with nginx or any static file server:
```bash
# Using serve
npx serve -s build -l 3000

# Using nginx
# Copy build/ contents to nginx html directory
```

### Environment Variables
Set these environment variables for production:

```bash
# Database
export SPRING_DATASOURCE_URL=jdbc:postgresql://your-db-host:5432/onboarding_db
export SPRING_DATASOURCE_USERNAME=your-username
export SPRING_DATASOURCE_PASSWORD=your-password

# Server
export SERVER_PORT=8080
```

## Docker Deployment (Optional)

### Backend Dockerfile
```dockerfile
FROM openjdk:17-jdk-slim
COPY target/onboarding-flow-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### Frontend Dockerfile
```dockerfile
FROM node:16-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
```

## Cloud Deployment Options

### Heroku
1. Create Heroku apps for frontend and backend
2. Add PostgreSQL addon
3. Deploy using Git

### AWS
1. Use Elastic Beanstalk for backend
2. Use S3 + CloudFront for frontend
3. Use RDS for PostgreSQL

### Railway
1. Connect GitHub repository
2. Add PostgreSQL service
3. Deploy automatically

## Monitoring and Logs

### Backend Logs
- Application logs: `backend.log`
- Spring Boot actuator: http://localhost:8080/actuator/health

### Frontend Logs
- Browser console for client-side errors
- Network tab for API call debugging

## Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Check PostgreSQL is running
   - Verify database credentials
   - Ensure database exists

2. **CORS Errors**
   - Backend CORS is configured for localhost:3000
   - Update CORS settings for production domains

3. **Port Conflicts**
   - Backend: Change `server.port` in application.yml
   - Frontend: Change port in package.json scripts

4. **Build Failures**
   - Check Java version (17+)
   - Check Node.js version (16+)
   - Clear Maven cache: `mvn clean`
   - Clear npm cache: `npm cache clean --force`
