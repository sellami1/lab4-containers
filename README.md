# Lab 4 - Containerization

## 📌 Description  
This lab focuses on **containerization** using Docker. The goal is to understand the differences between virtual machines (VMs) and containers, and to learn how to use containerization tools, particularly Docker, on both Windows and Ubuntu.

---

## 🎯 Objectives  
- Understand the difference between VMs and Containers  
- Learn to use containerization tools (Docker)  
- Install and configure Docker on Windows and Ubuntu  
- Use DockerHub to upload and manage images  
- Create and manage containers  

---

## Demos
## Docker ops on Desktop (Windows)

---

## Docker ops on Linux
#### Docker installation and engine status on Linux (Arch)
![](demos/0.jpg)
Note: Docker service's disabled due to system (VM) startup speed.

#### Pulling docker image (Nginx: Alpine)
![](demos/1.jpg)
Note: Image's already exists locally.

#### Running docker image/container (8080 port exposed)
![](demos/2.jpg)
Note: Docker container's running on an Arch VM, [vm-ip]:8080 on host accesses nginx's default webpage.

#### Stoping docker container
![](demos/3.jpg)
Note: And checking all container (both states: stoped/running).

#### Cleaning stoped containers
![](demos/4.jpg)
Note: And checking all container (both states: stoped/running).

#### Listing local docker images + running an interactive bash session on that image.
![](demos/5.jpg)

#### Docker container's logs.
![](demos/7.jpg)
Note: Check running containers and logs using "docker logs" command.

#### Inspecting container's meta-data.
![](demos/inspect.gif)
Note: Using "docker inspect" command.

#### Stop/remove containers and images.
![](demos/8.jpg)

---

## 📄 Prerequisites  
- A Windows system for Exercise 1  
- An Ubuntu system (or virtual machine) for Exercise 2  
- Internet connection to download Docker and access DockerHub  

---

## 📚 Useful Resources  
- [Official Docker Documentation](https://docs.docker.com/)  
- [Docker Hub](https://hub.docker.com/)  
- Beginner-friendly Docker tutorials  

---

## 👨‍🏫 Author  
**Haithem Harisi** – 2022  
Course: RSI3 – DataCenter Management  
Institution: ISET Tozeur  

---

## 📄 Source File  
The original lab document is available here: [Lab4 - Conteneurisation.pdf](Lab4%20-%20Conteneurisation.pdf)

---

## 🏷️ Tags  
`Docker`, `Containerization`, `VM vs Container`, `Docker Desktop`, `Ubuntu`, `DockerHub`, `ISET Tozeur`, `RSI3`