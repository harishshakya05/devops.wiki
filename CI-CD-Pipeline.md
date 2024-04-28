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












 

   






