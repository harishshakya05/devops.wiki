# Docker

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

# Step7:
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
![image](https://github.com/harishshakya05/devops/assets/86288257/61bf8e4a-b593-4dd5-8ad1-b17cf911ae6c)

