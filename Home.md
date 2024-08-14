# Welcome to the 7376221CS280_22AM0XG wiki!
## 1. Docker Desktop Installation
![image](https://github.com/user-attachments/assets/d29ee676-5599-426c-8e27-60a8f3debcce)
### After installation login to docker desktop

## 2. Python-3.10.11 and Visual Studio code already installed
![image](https://github.com/user-attachments/assets/54860f4b-cca4-4259-87da-fa0863416c12)
![image](https://github.com/user-attachments/assets/68aeed8e-81ca-418f-bb3e-12b69e7ee897)

### 3. Docker Cli commands

* docker pull
* docker images
* docker run

![Screenshot 2024-08-12 144355](https://github.com/user-attachments/assets/c6a73a3a-024e-465b-93fb-b8d483a28ca6)
* docker start
* docker stop
* docker restart
* docker ps
* docker logs

![Screenshot 2024-08-12 144711](https://github.com/user-attachments/assets/e2b8f347-97fd-4068-9106-26242b01d78b)
![Screenshot 2024-08-12 145047](https://github.com/user-attachments/assets/221dccac-e722-4a44-93e8-ccdc5e31ceab)

## 4. PORT MAPPING
docker run -itd -p 80:80 nginx

![Screenshot 2024-08-12 150129](https://github.com/user-attachments/assets/8449253f-5a80-4392-ac7d-460d9ba2d9aa)
![Screenshot 2024-08-12 150334](https://github.com/user-attachments/assets/e894b850-b77b-497d-84c8-f882c5ea3f1b)

### Running in port 7777 in local browser
![Screenshot 2024-08-12 150532](https://github.com/user-attachments/assets/10d6317b-22b0-4478-bc4d-837be31278ee)

## 5. Create a simple Flask Application
![Screenshot 2024-08-12 162514](https://github.com/user-attachments/assets/8ffb6ac9-d9f4-4e86-a1bd-61839de51da7)

### Run the flask application in localhost with default port 5000
![Screenshot 2024-08-12 153303](https://github.com/user-attachments/assets/ef301047-ca12-4722-9346-f1974bdc1341)
![Screenshot 2024-08-12 153319](https://github.com/user-attachments/assets/695207a1-b0d2-4e69-a63b-7df7cf96d7fa)
![Screenshot 2024-08-12 154109](https://github.com/user-attachments/assets/2b225f2a-e470-4fa7-83e2-a5cbc1825ca4)


## 6. Create a Dockerfile to build the application into a docker image
![Screenshot 2024-08-12 162506](https://github.com/user-attachments/assets/7507b7a2-4891-481a-ba80-86a9d50d5f48)

### Build the application into docker image using the command docker build
![Screenshot 2024-08-12 162322](https://github.com/user-attachments/assets/0d722f35-1b1e-4642-9018-ab6e8e89600e)
 
### Check the build and Start a container 
![Screenshot 2024-08-12 163438](https://github.com/user-attachments/assets/27acdb53-9826-4f81-a88f-556ebd012950)
![Screenshot 2024-08-12 163457](https://github.com/user-attachments/assets/d3ae60b9-f339-4670-b8de-c8f5d079ecbb)

## 7. Login and push docker to Docker Hub
![Screenshot 2024-08-13 145342](https://github.com/user-attachments/assets/9707649a-aead-4c8a-a9a8-bc05ec50c556)
![Screenshot 2024-08-13 143312](https://github.com/user-attachments/assets/984c7b44-dad8-44d2-a7f4-ec59b0902215)


## 8. Pull Friend's Docker (7376221CS314-Sri Sivaram A)
![Screenshot 2024-08-13 145721](https://github.com/user-attachments/assets/8c370956-8c5c-4d74-aba3-ce59ee81fe33)

## 9. Starting Friend's docker in container and executing
![image](https://github.com/user-attachments/assets/4c25eb02-c153-482b-ad67-4a9c452d868c)
![image](https://github.com/user-attachments/assets/6ed3fc29-55f0-4581-b250-8a6798d82daf)

## 10. Remove Docker
### i. Delete the container
### ii. Delete the docker
![Screenshot 2024-08-13 092138](https://github.com/user-attachments/assets/87572d0c-7a87-4cc3-abc8-96cb239ee8e2)

## 11. Various docker commands
### docker inspect
![Screenshot 2024-08-13 092400](https://github.com/user-attachments/assets/783edb43-b8bf-45ee-8d88-7f6545f4618d)
### docker save
![Screenshot 2024-08-13 093259](https://github.com/user-attachments/assets/4b47c2ba-2306-42f8-8ef1-c55c280f1fb1)

* docker load
* docker exec 
![Screenshot 2024-08-13 093716](https://github.com/user-attachments/assets/b0918612-124b-418f-8323-c5d8a8e479df)

### docker system prune
![Screenshot 2024-08-13 094513](https://github.com/user-attachments/assets/06e1eb92-fbd3-4ff8-9b53-5e07d9c158d1)

### docker history
![Screenshot 2024-08-13 094635](https://github.com/user-attachments/assets/809844b5-b357-4485-8149-957796d7ea31)

## 12. Docker Compose Commands
### Create compose.yml for ritthyk/flsk-app and nginx
![image](https://github.com/user-attachments/assets/9fbb8724-9fac-45fd-9a58-28fde0059c61)
* docker compose version
![Screenshot 2024-08-13 143215](https://github.com/user-attachments/assets/57e0ff4a-d58d-4801-bde6-ea50b1594fc2)
* docker compose up
![Screenshot 2024-08-13 143443](https://github.com/user-attachments/assets/f59ef852-945e-4ad0-874f-a70b87a0dfdf)

* docker compose ps
![Screenshot 2024-08-13 143456](https://github.com/user-attachments/assets/98b182de-c00c-4936-ab13-9654aa49ed13)

* docker compose down
![Screenshot 2024-08-13 144300](https://github.com/user-attachments/assets/0d1b9e07-d7ad-4892-b906-6d2d197ad6ca)

* docker compose logs
* docker compose restart
* docker compose history
* docker compose up -d
![Screenshot 2024-08-13 144238](https://github.com/user-attachments/assets/8ca8354c-dc72-4afc-848a-eeb26735870b)

## 13. Simple Machine Learning Application
### app.py
![Screenshot 2024-08-14 113754](https://github.com/user-attachments/assets/da1cb107-a365-4ce3-bc06-cc7014dda36f)

## 14. Dockerfile for ML APP
### Dockerfile
![Screenshot 2024-08-14 113850](https://github.com/user-attachments/assets/978b0cee-b445-4030-b534-1c2cd3ea3883)

## 15. ml-app-build
* docker build -t ritthyk/ml-app
![image](https://github.com/user-attachments/assets/cf87c19a-f094-4819-9d9e-87bbe60c015c)

## 16. ml-app-run
* docker run -it ritthyk/ml-app
![image](https://github.com/user-attachments/assets/f9a411c5-f1ee-4220-bc6e-7f3c1094c6f8)

## 17. ml-app-push
![image](https://github.com/user-attachments/assets/c1f9e702-12a5-447e-b765-8dd04ca0a5ec)

## 18. Compose file for flask-app and ml-app
![image](https://github.com/user-attachments/assets/c2371d6a-c266-45cc-8e20-28274b0ea72a)

## 19. docker compose up
![image](https://github.com/user-attachments/assets/a6a20bca-82a7-4af3-923f-0c8e24604707)

## 20. Output for both flask-app and ml-app
### FLASK APP OUTPUT
![image](https://github.com/user-attachments/assets/0eb3b9d3-bfcc-40f4-aebd-b68d6cd3a6ca)

### ML APP OUTPUT
![image](https://github.com/user-attachments/assets/abd935a7-1e59-463e-b99c-87de129af49b)
 

