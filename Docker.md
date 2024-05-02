# Docker
Docker file --------> Docker image -------------> Docker container

# Step1: Create EC2 instance and connect
![image](https://github.com/harishshakya05/devops/assets/86288257/1fdc4901-2b69-4fd2-adcf-b204d5723898)

# Step2: Install Docker

```
sudo apt-get update
sudo apt-get install docker.io
```
# Step3: Check Docker status
```
systemctl status docker
```
![image](https://github.com/harishshakya05/devops/assets/86288257/76877594-0ec6-42bb-a756-bd58b665a3e0)

# Step4: Here you can see it is installed dockerD andcontainerD
![image](https://github.com/harishshakya05/devops/assets/86288257/560ec5c8-7a87-4f1b-a950-38710887e2c1)

# Step5: to check running container
```
docker ps
```
To check all running/stopped/died docker container
```
docker ps -a
```
![image](https://github.com/harishshakya05/devops/assets/86288257/980c791a-c14f-4482-b652-1b77c510d810)

# Step6: it's giving permission error. to fix this we need to give permission to current user that is ubuntu.
To check group
```
cat /etc/group
```
To add current user to docker group
```
sudo usermod -aG docker $USER
```
![image](https://github.com/harishshakya05/devops/assets/86288257/114452e1-0657-475f-818c-ff3f57aeffea)
![image](https://github.com/harishshakya05/devops/assets/86288257/5695a07a-fd34-4a5a-b8f8-c1fa843089d8)

# Step7: To reboot server
To reboot 
```
sudo reboot
```
![image](https://github.com/harishshakya05/devops/assets/86288257/af5267fb-192f-4402-b306-7472f55ff3ce)

# Step8: To check running docker container
To reboot 
```
sudo reboot
```
Now you can see docker ps command is working
![image](https://github.com/harishshakya05/devops/assets/86288257/61bf8e4a-b593-4dd5-8ad1-b17cf911ae6c)

# Step9: create docker-projects directory for creating projects
![image](https://github.com/harishshakya05/devops/assets/86288257/ac1d414a-599f-4ad2-9b46-910d52e50001)

# Step10: create node-app for node project
To clone project from git 
```
git clone https://github.com/harishshakya05/node-todo-cicd.git
```
![image](https://github.com/harishshakya05/devops/assets/86288257/f39fa2cc-c10e-46a8-9787-7565191b1f00)

# Step11: to remove already exist docker file
remove Dockerfile 
```
rm Dockerfile 
```
![image](https://github.com/harishshakya05/devops/assets/86288257/4b9a746f-6ba1-43ec-95ef-cabd87e676f3)

# Step12: create docker file
```
vim Dockerfile 
```
![image](https://github.com/harishshakya05/devops/assets/86288257/8a8852b1-c5ac-4e0a-b214-1666c48bb71c)


# Step13: create docker image
```
docker build -t node-app:latest .
```
![image](https://github.com/harishshakya05/devops/assets/86288257/8f47199f-1f87-4915-b24e-34e86f1a1866)

# Step14: To see docker image
```
docker images 
```
![image](https://github.com/harishshakya05/devops/assets/86288257/ff0d2e94-6492-4186-b8b2-5376eab994e4)

# Step15: To remove docker image
```
docker rmi -f <image id>
```
# Step16: To run docker container
```
docker run -d -p 8000:8000 node-app:latest
```
![image](https://github.com/harishshakya05/devops/assets/86288257/aa2ed77d-5f45-4bdc-aa99-bba6a6712177)

# Step17: now go to security and add 8000 port in inbound rule

![image](https://github.com/harishshakya05/devops/assets/86288257/b3702142-8d00-474d-8b2a-a2fe50c7e4e2)


# Step18: To check running docker container
```
docker ps
```
![image](https://github.com/harishshakya05/devops/assets/86288257/203c27c3-fc97-4152-b82b-d5af2c43adf5)


# Step19: now can check in browser

![image](https://github.com/harishshakya05/devops/assets/86288257/c7dbb9ec-d4af-4f05-94e6-231b952c5f76)

# Step20: To kill docker container
```
docker kill <docker id>
```
