# Getting the app up and running 
Install Docker
(Tip: docker images to see the IDs of your images)

## Setting up MongoDB
* Download https://github.com/robisrob/domygroceries/blob/master/database/Dockerfile
* Make an image from the DockerFile (Docker build.)
* Run the image on port 27017 (example: sudo docker run -p 27017:27017 9785084f734f)

## Run the Application
* Download https://github.com/robisrob/domygroceries/blob/master/Dockerfile
* Make an image from the DockerFile (Docker build .)
* Run the image (example: docker run -p 8080:8080 -w="/domygroceries" d9059be2cbb8 gradle run)

## Test the Application
* Surf to http://localhost:8080/tests




