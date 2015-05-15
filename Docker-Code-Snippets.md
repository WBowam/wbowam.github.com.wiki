Date: 2015-05-15   
Title: Docker 命令碎片   
Tags: Snippets, Docker  
Category: IT  



#### build DockerFile
```
sudo docker build .
```  

#### stop or rm all running container
```
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
```