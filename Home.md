# FLASK HELLO WORLD IN DOCKER


1. Created an account in Docker Hub(Username hanish1103k)

2. Installed Docker Desktop

![image](https://github.com/user-attachments/assets/d7afe689-65d2-4fb2-b977-23f621d4b166)

3. Installed the 3.12.5 version of python

4. Commands of docker

i. docker version
![image](https://github.com/user-attachments/assets/413c2e54-bdc2-4b5a-9266-b534e1c96df5)

ii. docker info

![image](https://github.com/user-attachments/assets/8ce6f9b5-0ded-473d-8c01-43a203b0573a)

iii. docker --help

![image](https://github.com/user-attachments/assets/f212fc2a-ad66-4295-822b-24db25310059)

![image](https://github.com/user-attachments/assets/9e8d356d-441e-400f-bba8-e11a2130fe0c)

![image](https://github.com/user-attachments/assets/44523cb9-0ddf-4d00-a97f-94b5fcf968c8)

iv. docker login

v. docker logout

vi. docker search<image name>

vii. docker images

viii. docker pull<name of the image>

ix. docker push

x. docker stop, docker restart

xi. docker logs

xii. docker run -itd
docker build -t
docker run -p <port name>
docker container logs
docker push

xiii. FROM, RUN, LABEL, LOAD, COPY, CMD, WORKDIR, MAINTAINER

xiv. docker ps, docker ps -a
----------------------------------------

5. Created a simple flask file for displaying a hello, world message using python in vscode

![image](https://github.com/user-attachments/assets/943c2bf9-aea2-4034-bcf0-032b3bc07efd)

6. executed the file using python filename.py
![image](https://github.com/user-attachments/assets/30c058a2-8ab8-4353-a98d-5b7c78042a8f)
![image](https://github.com/user-attachments/assets/a5e44387-18c5-407d-a2ac-eb786c3f4f09)
![image](https://github.com/user-attachments/assets/ab7933f8-99d1-4ce2-83df-b363b7fe9f2d)

7. Created a DockerFile to automate the manual work
![image](https://github.com/user-attachments/assets/4355692f-31f3-414d-b88b-c99c845cc4db)

8. Created the docker image
![image](https://github.com/user-attachments/assets/62f98c75-336d-45a2-b868-51a0db05a5c8)


9. Build the docker using  docker **build -t hanish1103k/my-flask-app .**
![image](https://github.com/user-attachments/assets/6a3167df-55b2-4321-bed8-0e68b4316968)


10. Checked the docker hub for the image
![image](https://github.com/user-attachments/assets/7087a727-a23d-4b7f-9758-a871cc74a7c5)

11. Pulled one of the participant’s docker images and verified it. Using docker pull <username>/<image name>
![image](https://github.com/user-attachments/assets/efb02c0a-63a5-47d0-ac1e-5aa37e874e8a)
![image](https://github.com/user-attachments/assets/9ef7fda1-6202-44fa-8907-9a5b3a9b8072)
/getdetails
![image](https://github.com/user-attachments/assets/f4ddc890-868d-42e5-9a35-865639254a38)