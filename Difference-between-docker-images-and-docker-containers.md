S.NO	Docker Image	                                                                            

1 It is Blueprint of the Container.	                                                 
2 Image is a logical entity.	                                                        
3 Image is created only once.	                                                   
4 Images are immutable.	                                          
5 Images does not require computing resource to work.	            
6 To make a docker image, you have to write script in Dockerfile.	          
7 Docker Images are used to package up applications and pre-configured server environments.	
     
 Docker Container.
1 It is instance of the Image.
2 Container is a real world entity.
3 Containers are created any number of times using image.
4 It changes only if old image is deleted and new is used to build the container.
5 It requires computing resources to run as they run as Docker Virtual Machine.
6 To make container from image, you have to run “docker build .” command.
7 Containers use server information and file system provided by image in order to operate.