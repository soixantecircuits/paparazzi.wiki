We follow the module pattern. This means that you do not get one big application but a series of little applications that will communicate together to obtain the final result.

You have running application on the raspberry pi, we call them the `client applications` and you have `server applications` that runs on a server.

The big picture is as follow : 

- Client application: 
 - zhaoxiangjs: control the camera (raspberry cam or Canon EOS), allow to set the settings thru an API, plus take a picture using websocket or HTTP Rest API.
 - watchy: tell Nuwa that there is a new picture ready to be fetched
 - bash script: clean any temp file to keep things clean

- Server application: 
 - Nuwa: Make sure everyone is here and save images as a movie when the client app tells to fetch them.
 - webrecorder: ask the zhaoxiangjs to take a picture and assign a uniq `ID` to identify a shoot session.
 - gallery viewer: depending on your need you might need more application to share content with social network or using email. This application could be on an iPad or a touchscreen.

- Setup application: 
 - raspi-cluster: this set of bash script will allow you to deploy the ISO image of the raspberry pi easily on multiple devices.
 - Lucca: it will help you to calibrate the cameras and check the quality of the images. It also allow to communicate to each camera.
 - Fechty: it will help you to check if raspberry computer is reachable and if the camera is connected


