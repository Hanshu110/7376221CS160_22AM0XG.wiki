# Flask Hello World in Docker

## 1. Docker Setup

1. **Created accounts in Docker Hub and Linkedin**

2. **Docker Desktop Installation**: Installed Docker Desktop on the local machine.

   ![Docker Desktop Installation](https://github.com/user-attachments/assets/d7afe689-65d2-4fb2-b977-23f621d4b166)

3. **Python Installation**: Installed Python version 3.12.5.
check version using the command ```python --version``` in cmd

4. **Docker Commands Overview**:
   
   - `docker --version`: Check Docker version.
     ![Docker Version](https://github.com/user-attachments/assets/413c2e54-bdc2-4b5a-9266-b534e1c96df5)
   
   - `docker info`: Display system-wide information about Docker.
     ![Docker Info](https://github.com/user-attachments/assets/8ce6f9b5-0ded-473d-8c01-43a203b0573a)
   
   - `docker --help`: Show help information about Docker commands.
     ![Docker Help](https://github.com/user-attachments/assets/f212fc2a-ad66-4295-822b-24db25310059)
   
   - `docker login` / `docker logout`: Authenticate and log out from Docker Hub.
   
   - `docker search nginx`: Search for images on Docker Hub.
   
   - `docker images`: List all Docker images on the local machine.
   
   - `docker pull nginx`: Download the `nginx` image from Docker Hub.
   
   - `docker push <username>/<image_name>`: Upload an image to Docker Hub.
   
   - `docker stop <container_id>`, `docker restart <container_id>`: Manage container states.
   
   - `docker run -itd nginx`, `docker build -t <username>/<image_name>`, `docker run -p <port_name>`, `docker container logs <container_id>`, `docker push <username>/<image_name>`: Various commands to manage containers and images.
   
   - Dockerfile Instructions: `FROM`, `RUN`, `LABEL`, `COPY`, `CMD`, `WORKDIR`, `MAINTAINER`.

   - `docker ps`, `docker ps -a`: List running and all containers.

## 2. Flask Application Setup

5. **Flask Application**: Created a simple Flask application to display a "Hello, World!" message using Python in Visual Studio Code.

   ![Flask Application](https://github.com/user-attachments/assets/943c2bf9-aea2-4034-bcf0-032b3bc07efd)

6. **Running Flask Application**: Executed the Flask application file using `python filename.py`.

   ![Running Flask](https://github.com/user-attachments/assets/30c058a2-8ab8-4353-a98d-5b7c78042a8f)
   ![Flask Output](https://github.com/user-attachments/assets/a5e44387-18c5-407d-a2ac-eb786c3f4f09)
   ![Flask Console](https://github.com/user-attachments/assets/ab7933f8-99d1-4ce2-83df-b363b7fe9f2d)

## 3. Dockerizing the Flask Application

7. **Dockerfile Creation**: Created a Dockerfile to automate the process of building a Docker image for the Flask application.

   ![Dockerfile](https://github.com/user-attachments/assets/4355692f-31f3-414d-b88b-c99c845cc4db)

8. **Building Docker Image**: Built the Docker image using the command `docker build -t hanish1103k/my-flask-app .`.

   ![Docker Image Build](https://github.com/user-attachments/assets/62f98c75-336d-45a2-b868-51a0db05a5c8)
![image](https://github.com/user-attachments/assets/312df6e9-2cca-4497-b957-c3a492ce3efd)


9. **Docker Hub Verification**: Verified the Docker image on Docker Hub.

   ![Docker Hub Image](https://github.com/user-attachments/assets/7087a727-a23d-4b7f-9758-a871cc74a7c5)

## 4. Image Verification

10. **Pulling and Verifying Images**: Pulled and verified a participant's Docker image using `docker pull <username>/<image_name>`.
    #Pulled riyas's image
![image](https://github.com/user-attachments/assets/d8416d68-8077-45d8-b39a-995fe75c6108)


    ![Pulling Docker Image](https://github.com/user-attachments/assets/efb02c0a-63a5-47d0-ac1e-5aa37e874e8a)
    ![Verifying Docker Image](https://github.com/user-attachments/assets/9ef7fda1-6202-44fa-8907-9a5b3a9b8072)

    **Endpoint Verification**: Pulled mohamaduriyas's image using `docker pull mohamaduriyas/hello-world`
    
![image](https://github.com/user-attachments/assets/4085ec70-d559-4074-b094-4f06eb5630be)

![image](https://github.com/user-attachments/assets/4afa977e-c5b7-48bf-92e7-1a7487a86fe9)

![image](https://github.com/user-attachments/assets/e8d7a39d-7617-4bdd-86f3-8df9c24b1dfb)

![image](https://github.com/user-attachments/assets/461049eb-2abf-4712-9c55-1b3db9bcb92a)

![image](https://github.com/user-attachments/assets/181daff8-a60a-4eaa-9331-493faaf3ab62)



--------------------------------------------------------------------------------------------------------------------

### 3. Building the Docker Image

Open a terminal in the directory containing your `Dockerfile` and `filename.py`, and run the following command to build the Docker image:

```bash
docker build -t hanish1103k/my-flask-app .
```

### 4. Running the Docker Container

Run the Docker container with the following command:

```bash
docker run -p 5000:5000 hanish1103k/my-flask-app
```

This maps port 5000 on your host to port 5000 on the Docker container, allowing you to access the Flask application from your web browser at `http://localhost:5000`.

### 5. Docker Commands Overview

- **Check Docker version**:
  ```bash
  docker --version
  ```

- **Display Docker system-wide information**:
  ```bash
  docker info
  ```

- **Log in to Docker Hub**:
  ```bash
  docker login
  ```

- **Log out of Docker Hub**:
  ```bash
  docker logout
  ```

- **Search for an image**:
  ```bash
  docker search nginx
  ```

- **List all Docker images**:
  ```bash
  docker images
  ```

- **Pull an image from Docker Hub**:
  ```bash
  docker pull nginx
  ```

- **Remove an image**:
  ```bash
  docker rmi <image_name>
  ```

- **Push an image to Docker Hub**:
  ```bash
  docker push <username>/<image_name>
  ```

- **List running containers**:
  ```bash
  docker ps
  ```

- **List all containers** (including stopped ones):
  ```bash
  docker ps -a
  ```

- **Stop a running container**:
  ```bash
  docker stop <container_id>
  ```

- **Restart a container**:
  ```bash
  docker restart <container_id>
  ```

- **Run a container interactively in detached mode**:
  ```bash
  docker run -itd nginx
  ```

- **Run a container on a specific port**:
  ```bash
  docker run -itd -p 5000:5000 nginx
  ```

- **Inspect an image**:
  ```bash
  docker inspect <username>/<image_name>
  ```

- **Execute into a container**:
  ```bash
  docker exec -it <container_id> /bin/bash
  ```

- **Exit from a container**:
  ```bash
  exit
  ```

- **Save an image as a TAR file**:
  ```bash
  docker save -o nginx.tar nginx
  ```

- **Load an image from a TAR file**:
  ```bash
  docker load -i nginx.tar
  ```

- **Rename a container**:
  ```bash
  docker rename <old-container-name> <new-container-name>
  ```

- **Check the history of an image**:
  ```bash
  docker history <username>/<image_name>
  ```


# Day2 DOCKERIZING THE ML MODEL

# app.py

![image](https://github.com/user-attachments/assets/91fc97e0-af62-45ae-91b4-757f147ef5ac)

# Dockerfile
![image](https://github.com/user-attachments/assets/c05849c9-06e2-4c16-9963-063fcebf45af)

# requirements.txt
![image](https://github.com/user-attachments/assets/24d83b9e-c8d5-4599-8e16-c365b5231b5f)

#Build the Dockerfile
![image](https://github.com/user-attachments/assets/556c6470-f662-49ba-b52f-53c0bc2dee6e)
![image](https://github.com/user-attachments/assets/560a8a6b-8657-471d-b2ae-f513edaf2af1)


# DOCKER my-python-app result
![image](https://github.com/user-attachments/assets/d75cc5bf-e174-4aab-8f20-91776ac02f40)

# Docker compose of flask application and ML application

1. Directory
# Here app is the day1 task and final is the day2 task folder respectively
![image](https://github.com/user-attachments/assets/56a972ee-9967-414d-a67d-91a26e955db5)

2. docker-compose.yml
Created a docker-compose.yml file in project-root directory with the following content:
![image](https://github.com/user-attachments/assets/3e58eca6-1457-44b8-b226-a2b2a41f6774)

3. Running the Containers using the cmd `docker-compose up --build`
![image](https://github.com/user-attachments/assets/a39ef824-95a2-42a9-a4d4-236315d16a54)
![image](https://github.com/user-attachments/assets/0e8b6898-36bb-4892-9114-9b11f4060e02)
![image](https://github.com/user-attachments/assets/d5d8e9f8-530d-435a-ba42-9752b035f099)

### 1. Access the Flask App in Your Browser
The Flask app is running on port 5000, either
- [http://localhost:5000](http://localhost:5000)
- [http://127.0.0.1:5000](http://127.0.0.1:5000)
![image](https://github.com/user-attachments/assets/edd87e9e-5b61-471a-9f15-251383f3602f)


### 2. Testing the Additional Route
route (`/getdetails`)
![image](https://github.com/user-attachments/assets/ab610cf0-6b2c-4d92-bbbb-6167a9114e87)

- [http://localhost:5000/getdetails](http://localhost:5000/getdetails)
- [http://127.0.0.1:5000/getdetails](http://127.0.0.1:5000/getdetails)

### 3. Machine Learning App
![image](https://github.com/user-attachments/assets/f17afd75-9ac1-494f-b087-9dee18b996c8)




