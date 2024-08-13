# Dockerizing a Flask and Machine Learning Application

## 1. Docker Setup

### 1.1 Account Creation

- **Docker Hub**: Created an account on [Docker Hub](https://hub.docker.com).
- **LinkedIn**: Created an account to network with professionals.

### 1.2 Docker Desktop Installation

- Installed Docker Desktop on the local machine.
  
  ![Docker Desktop Installation](https://github.com/user-attachments/assets/d7afe689-65d2-4fb2-b977-23f621d4b166)

### 1.3 Python Installation

- Installed Python 3.12.5.
- Verified installation with:
  ```bash
  python --version
  ```

### 1.4 Key Docker Commands

- **Check Docker Version**:
  ```bash
  docker --version
  ```
  ![Docker Version](https://github.com/user-attachments/assets/413c2e54-bdc2-4b5a-9266-b534e1c96df5)
  
- **System Information**:
  ```bash
  docker info
  ```
  ![Docker Info](https://github.com/user-attachments/assets/8ce6f9b5-0ded-473d-8c01-43a203b0573a)
  
- **Help**:
  ```bash
  docker --help
  ```
  ![Docker Help](https://github.com/user-attachments/assets/f212fc2a-ad66-4295-822b-24db25310059)

- **Container Management**:
  - Start a container:
    ```bash
    docker run -itd nginx
    ```
  - Stop a container:
    ```bash
    docker stop <container_id>
    ```
  - Restart a container:
    ```bash
    docker restart <container_id>
    ```

- **Image Management**:
  - List images:
    ```bash
    docker images
    ```
  - Pull an image:
    ```bash
    docker pull nginx
    ```
  - Push an image:
    ```bash
    docker push <username>/<image_name>
    ```
  - Build an image:
    ```bash
    docker build -t <username>/<image_name> .
    ```

- **Container Inspection**:
  - List running containers:
    ```bash
    docker ps
    ```
  - List all containers (including stopped ones):
    ```bash
    docker ps -a
    ```
  - View container logs:
    ```bash
    docker container logs <container_id>
    ```
### 1.5 Docker CLI Commands
To include the 25 Docker CLI commands in your GitHub wiki, you can organize them into a dedicated section with clear descriptions and examples. Here's how you can format it:

---

## 1.5 Docker CLI Commands

### 1. Docker Version and System Information

- **Check Docker version**:
  ```bash
  docker --version
  ```
  Displays the installed version of Docker.

- **Display Docker system-wide information**:
  ```bash
  docker info
  ```
  Shows detailed information about Docker's configuration and status on your machine.

### 2. Docker Hub Authentication

- **Log in to Docker Hub**:
  ```bash
  docker login
  ```
  Authenticates your Docker client with Docker Hub.

- **Log out of Docker Hub**:
  ```bash
  docker logout
  ```
  Logs out of your Docker Hub account.

### 3. Docker Image Management

- **Search for an image on Docker Hub**:
  ```bash
  docker search nginx
  ```
  Searches Docker Hub for images related to `nginx`.

- **List all Docker images**:
  ```bash
  docker images
  ```
  Lists all images stored locally on your machine.

- **Pull an image from Docker Hub**:
  ```bash
  docker pull nginx
  ```
  Downloads the `nginx` image from Docker Hub to your local machine.

- **Remove an image**:
  ```bash
  docker rmi <image_name>
  ```
  Removes the specified image from your local Docker storage.

- **Push an image to Docker Hub**:
  ```bash
  docker push <username>/<image_name>
  ```
  Uploads a local image to your Docker Hub repository.

- **Inspect an image**:
  ```bash
  docker inspect <username>/<image_name>
  ```
  Displays detailed information about the specified image.

- **Check the history of an image**:
  ```bash
  docker history <username>/<image_name>
  ```
  Shows the history of commands that were used to create the image.

### 4. Docker Container Management

- **List running containers**:
  ```bash
  docker ps
  ```
  Lists all currently running containers.

- **List all containers (including stopped ones)**:
  ```bash
  docker ps -a
  ```
  Lists all containers, whether they are running or stopped.

- **Stop a running container**:
  ```bash
  docker stop <container_id>
  ```
  Stops a container by its ID.

- **Restart a container**:
  ```bash
  docker restart <container_id>
  ```
  Restarts a container by its ID.

- **Run a container interactively in detached mode**:
  ```bash
  docker run -itd nginx
  ```
  Runs the `nginx` container in detached mode with an interactive terminal.

- **Run a container on a specific port**:
  ```bash
  docker run -itd -p 5000:5000 nginx
  ```
  Maps port 5000 on the container to port 5000 on the host machine.

- **Execute a command inside a running container**:
  ```bash
  docker exec -it <container_id> /bin/bash
  ```
  Opens an interactive shell inside the running container.

- **Rename a container**:
  ```bash
  docker rename <old-container-name> <new-container-name>
  ```
  Renames a container to a new name.

### 5. Docker Container Logging and Inspection

- **View logs of a container**:
  ```bash
  docker container logs <container_id>
  ```
  Displays the logs generated by the container.

- **Inspect a container**:
  ```bash
  docker inspect <container_id>
  ```
  Provides detailed information about the specified container.

### 6. Docker Image Export and Import

- **Save an image as a TAR file**:
  ```bash
  docker save -o nginx.tar nginx
  ```
  Exports an image to a TAR file for backup or transfer.

- **Load an image from a TAR file**:
  ```bash
  docker load -i nginx.tar
  ```
  Imports an image from a TAR file.

### 7. Docker Container Networking

- **Connect a container to a network**:
  ```bash
  docker network connect <network_name> <container_name>
  ```
  Connects an existing container to a Docker network.

- **Disconnect a container from a network**:
  ```bash
  docker network disconnect <network_name> <container_name>
  ```
  Disconnects a container from a Docker network.

### 8. Docker Container Cleanup

- **Remove a stopped container**:
  ```bash
  docker rm <container_id>
  ```
  Deletes a container that is no longer running.

- **Remove all stopped containers**:
  ```bash
  docker container prune
  ```
  Removes all stopped containers, freeing up system resources.

## 2. Flask Application Setup

### 2.1 Creating the Flask App

- Developed a simple Flask application to display "Hello, World!".
  
  ![Flask Application](https://github.com/user-attachments/assets/943c2bf9-aea2-4034-bcf0-032b3bc07efd)

### 2.2 Running the Flask Application

- Executed the Flask app using:
  ```bash
  python hello-world.py
  ```
  
  ![Running Flask](https://github.com/user-attachments/assets/30c058a2-8ab8-4353-a98d-5b7c78042a8f)
  
  ![Flask Output](https://github.com/user-attachments/assets/a5e44387-18c5-407d-a2ac-eb786c3f4f09)
  
  ![Flask Console](https://github.com/user-attachments/assets/ab7933f8-99d1-4ce2-83df-b363b7fe9f2d)

## 3. Dockerizing the Flask Application

### 3.1 Creating a Dockerfile

- Wrote a Dockerfile to containerize the Flask application.
  
  ![Dockerfile](https://github.com/user-attachments/assets/4355692f-31f3-414d-b88b-c99c845cc4db)

### 3.2 Building the Docker Image

- Built the Docker image with:
  ```bash
  docker build -t hanish1103k/my-flask-app .
  ```
  
  ![Docker Image Build](https://github.com/user-attachments/assets/62f98c75-336d-45a2-b868-51a0db05a5c8)

### 3.3 Verifying on Docker Hub

- Verified the Docker image on [Docker Hub](https://hub.docker.com).
  
  ![Docker Hub Image](https://github.com/user-attachments/assets/7087a727-a23d-4b7f-9758-a871cc74a7c5)

### 3.4 Running the Docker Container

- Run the container and map port 5000:
  ```bash
  docker run -p 5000:5000 hanish1103k/my-flask-app
  ```
- Access the application at [http://localhost:5000](http://localhost:5000).


### 3.4 Pulled Riyas's Image to my container in docker
```bash
docker pull mohamaduriyas/hello-world
```
```bash
docker build mohamaduriyas/hello-world
```
```bash
docker push mohamaduriyas/hello-world
```
![image](https://github.com/user-attachments/assets/7e902da6-ac7b-401a-8a13-48631410f356)
![image](https://github.com/user-attachments/assets/88f43422-6fc1-46da-90ef-ac48f54ef98f)
![image](https://github.com/user-attachments/assets/1140e686-7589-48f0-95d9-398ee63073d6)

## 4. Dockerizing the Machine Learning Model

### 4.1 Machine Learning App Setup

- Created a Python script to train a Random Forest classifier on the Iris dataset and save the model.
  
  ![ML App Code](https://github.com/user-attachments/assets/91fc97e0-af62-45ae-91b4-757f147ef5ac)

### 4.2 Creating a Dockerfile for ML App

- Wrote a Dockerfile to containerize the ML application.
  
  ![ML Dockerfile](https://github.com/user-attachments/assets/c05849c9-06e2-4c16-9963-063fcebf45af)

### 4.3 Building and Running the ML Docker Image

- Built the Docker image for the ML model:
  ```bash
  docker build -t hanish1103k/ml-app .
  ```
  
  ![Build ML Docker Image](https://github.com/user-attachments/assets/556c6470-f662-49ba-b52f-53c0bc2dee6e)

- Verified the result of the Docker container running the ML model:
  
  ![ML Docker Run Result](https://github.com/user-attachments/assets/d75cc5bf-e174-4aab-8f20-91776ac02f40)

## 5. Docker Compose for Flask and ML Apps

### 5.1 Project Directory Structure

- Organized the project into `app` (Flask app) and `final` (ML app) directories.
  
  ![Project Directory](https://github.com/user-attachments/assets/56a972ee-9967-414d-a67d-91a26e955db5)

### 5.2 Creating the Docker Compose File

- Created a `docker-compose.yml` file to manage both containers.
  
  ![Docker Compose](https://github.com/user-attachments/assets/3e58eca6-1457-44b8-b226-a2b2a41f6774)

### 5.3 Running Containers with Docker Compose

- Built and started the containers with:
  ```bash
  docker-compose up --build
  ```
  
  ![Docker Compose Up](https://github.com/user-attachments/assets/a39ef824-95a2-42a9-a4d4-236315d16a54)

### 5.4 Accessing the Applications

- **Flask Application**: Visit [http://localhost:5000](http://localhost:5000).
  
  ![Flask App Running](https://github.com/user-attachments/assets/edd87e9e-5b61-471a-9f15-251383f3602f)

- **Testing Additional Route**: Visit [http://localhost:5000/getdetails](http://localhost:5000/getdetails) for the custom route.
  
  ![Flask Route Test](https://github.com/user-attachments/assets/ab610cf0-6b2c-4d92-bbbb-6167a9114e87)

- **ML Application**: The model training runs and exits successfully.
  
  ![ML App Result](https://github.com/user-attachments/assets/f17afd75-9ac1-494f-b087-9dee18b996c8)