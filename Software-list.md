We follow the `module pattern` design. This means that you do not get one big application but a series of little applications that will communicate together to obtain a final result. Here, we aim at generating a video making the full round of a user.

You have running application on the raspberry pi, we call them the `client applications` and you have `server applications` that runs on a server. Finally you have tools that allows you to setup and do sysadmin stuff.

The big picture is as follow : 

A server application, named [webrecorder](https://github.com/soixantecircuits/web-recorder) ask cameras to shoot a photo using Websocket. The photo should be taken in less than `100ms`, then it is saved from memory on the disk in a temp directory. An other application named [watchy](https://github.com/soixantecircuits/watchy) check for any file existence in this `temp folder` and tells [nuwa](https://github.com/soixantecircuits/nuwa) server side application that a new photo is available.

##Client applications: 
 - [zhaoxiangjs](https://github.com/soixantecircuits/zhaoxiangjs): control the camera (raspberry cam or Canon EOS), allow to set the settings thru an API, plus take a picture using websocket or HTTP Rest API.
 - [watchy](https://github.com/soixantecircuits/watchy): tell Nuwa that there is a new picture ready to be fetched
 - bash script: clean any temp file to keep things clean

##Server applications: 
 - [Nuwa](https://github.com/soixantecircuits/nuwa): Make sure everyone is here and save images as a movie when the client app tells to fetch them.
 - [webrecorder](https://github.com/soixantecircuits/web-recorder): ask the [zhaoxiangjs](https://github.com/soixantecircuits/zhaoxiangjs) to take a picture and assign a uniq `ID` to identify a shoot session.
 - gallery viewer: depending on your need you might need more application to share content with social network or using email. This application could be on an iPad or a touchscreen.

##Tools and setup applications: 
 - [raspi-cluster](https://github.com/soixantecircuits/raspi-cluster): this set of bash script will allow you to deploy the ISO image of the raspberry pi easily on multiple devices.
 - [Lucca](https://github.com/soixantecircuits/lucca): it will help you to calibrate the cameras and check the quality of the images. It also allow to communicate to each camera.
 - [Fechty](https://github.com/soixantecircuits/fechty): it will help you to check if raspberry computer is reachable and if the camera is connected

All the application are running under Linux and Mac using python, node.js or C++.
