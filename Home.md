# Getting the app up and running 
Install Docker
(Tip: docker images to see the IDs of your images)

## Setting up MongoDB
* Download https://github.com/robisrob/domygroceries/blob/master/database/Dockerfile
* Make an image from the DockerFile (Docker build.)
* Run the image on port 27017 (example: sudo docker run -p 27017:27017 --name db 563b02f90c5a)

## Run the Application
* Download https://github.com/robisrob/domygroceries/blob/master/Dockerfile
* Make an image from the DockerFile (Docker build .)
* Run the image (example: sudo docker run -p 8080:8080 -w="/domygroceries" --name web --link db:db e8f19e88a7d1  gradle run 
)

## Test the Application
* Surf to http://localhost:8080/tests




