
# Docker Deployment Process for Project on Remote Host

**Host OS:** Ubuntu 18

## Clone the Repository
1. **Configure Deployment Key:**
   - Ensure that the deployment key is set up for this project.

2. **Clone Repository:**
   - ```bash
     git clone git@github.com:xxx/syncwiz-food-management-app.git
     ```

## Install Docker
To install Docker, run:
```bash
curl -fsSL https://get.docker.com/ | bash -s docker
```

## Stand-Alone Run

### Build and Run Backend Docker Container
1. Navigate to the backend directory:
   ```bash
   cd syncwiz-food-management-app/backend
   ```
2. Build the backend image:
   ```bash
   docker build -t backend-image .
   ```
3. Run the backend image:
   ```bash
   docker run -p 80:80 backend-image
   ```

### Build and Run Frontend Docker Container
1. Navigate to the frontend directory:
   ```bash
   cd syncwiz-food-management-app/frontend
   ```
2. Build the frontend image:
   ```bash
   docker build -t frontend-image .
   ```
3. Run the frontend image:
   ```bash
   docker run -p 80:80 frontend-image
   ```

**Project deploy successfully. 😊**

## Docker-Compose Run
1. Install Docker Compose:
   ```bash
   apt-get install docker-compose
   ```
2. Navigate to the project root directory:
   ```bash
   cd syncwiz-food-management-app/
   ```
3. Run Docker Compose:
   ```bash
   docker-compose up --build
   ```

**Project deploy successfully. 😊**

![](https://github.com/yangdunyu/syncwiz-food-management-app/blob/main/image/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20240509230739.png?raw=true)
