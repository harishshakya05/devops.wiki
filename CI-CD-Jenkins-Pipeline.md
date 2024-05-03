# CI/CD Pipeline

### Step1 - 
URL: https://www.jenkins.io/doc/book/installing/linux/
-- Install Java
```shell
sudo apt update
sudo apt install fontconfig openjdk-17-jre
java -version
openjdk version "17.0.8" 2023-07-18
OpenJDK Runtime Environment (build 17.0.8+7-Debian-1deb12u1)
OpenJDK 64-Bit Server VM (build 17.0.8+7-Debian-1deb12u1, mixed mode, sharing)
```

### Step2  - 
-- Install Jenkins
```shell
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install jenkins
```
### Step3  - 
```shell
curl localhost:8080
```

### Step4
 - Go to Security ->inbound roule->add new -> put 8080 port and choose ipv4 anywhere
 - Open public IP with port number 8080 in browser  
  ![image](https://github.com/alimhalinew/devops/assets/38875893/0b478ceb-a658-4e5a-bced-47759bd557a1)

### Step5
  - Get admin password
  ```shell
    sudo cat /var/lib/jenkins/secrets/initialAdminPassword
  ```
  ![image](https://github.com/alimhalinew/devops/assets/38875893/f7cd6674-787c-4072-b31a-8572c7c9fce8)

 ### Step6
  -- After login
  ![image](https://github.com/alimhalinew/devops/assets/38875893/e8c74b05-2bbc-40e6-b337-ef4b8d550ffe)

  ### Step7
  -- Selected suggested plugins
   ![image](https://github.com/alimhalinew/devops/assets/38875893/655ef335-2919-4501-a65f-b37eef7c05fa)

  ### Step8
  ![image](https://github.com/alimhalinew/devops/assets/38875893/588ac855-804d-43e2-8a1a-203a9de6a9ff)
 
  ### Step9
   ![image](https://github.com/alimhalinew/devops/assets/38875893/ff6a55b2-1b23-49c4-a522-65c6087db241)
 
  ### Step10
  ![image](https://github.com/alimhalinew/devops/assets/38875893/e650b3c5-4d7b-45de-bbc6-31b39f503e4c)

### Step11
![image](https://github.com/harishshakya05/devops/assets/86288257/23391da2-5c36-4732-9cba-2e062534bc03)

### Step12

![image](https://github.com/harishshakya05/devops/assets/86288257/8f29466d-2b1a-4931-9f09-0a260f0cc7cd)

![image](https://github.com/harishshakya05/devops/assets/86288257/54997727-a48c-4007-98e3-124db940c290)
![image](https://github.com/harishshakya05/devops/assets/86288257/5098d1ac-0840-48df-881a-1aeb7ec6eb87)
![image](https://github.com/harishshakya05/devops/assets/86288257/091b9b19-c8cb-4e70-9ca8-bf6be934879f)
![image](https://github.com/harishshakya05/devops/assets/86288257/8b3eb6ce-abe5-453a-aa7d-69f0f4c61824)

### Step13
![image](https://github.com/harishshakya05/devops/assets/86288257/2bcb7dc6-f236-4d31-be73-c3042b5196cb)

### Step14
![image](https://github.com/harishshakya05/devops/assets/86288257/ca2a66d1-9785-477e-bc6c-6685e74d5889)

![image](https://github.com/harishshakya05/devops/assets/86288257/14af5c54-6202-49ca-9a09-a1dbfa6605bd)

### Step15
![image](https://github.com/harishshakya05/devops/assets/86288257/3522fcfe-c682-4040-a245-835e1f22d414)

### Step16
![image](https://github.com/harishshakya05/devops/assets/86288257/ab5488bc-2097-4f1c-aade-29527c573b0e)

### Step17
  - install docker
  ```shell
    sudo apt-get install docker.io docker-compose -y
  ```
![image](https://github.com/harishshakya05/devops/assets/86288257/25a36395-a1cb-4cb6-9b80-8fe7a723d087)

### Step18
echo "#####CI CD Pipeline started####"
echo "code clone done"
docker build . -t django-notes-app:latest
echo "code build done"
docker-compose up -d
echo "code deployed"

### Step19
![image](https://github.com/harishshakya05/devops/assets/86288257/5fa98266-4335-49fe-9754-92f1a1d2ed3b)

### Step20
![image](https://github.com/harishshakya05/devops/assets/86288257/ee8269a5-0a5e-4508-ac63-b499bae63f8f)

### Step21
```
sudo usermod -aG docker $USER    
sudo usermod -aG docker jenkins
sudo systemctl restart docker
sudo systemctl restart jenkins
```









 

   






