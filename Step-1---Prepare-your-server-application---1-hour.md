As we have seen before, we will configure the server. This is fairly simple and consist of a series of README follow.

## Step 1 - webrecorder

Install it following this readme: https://github.com/soixantecircuits/web-recorder
Do not forget to check the port where you want it to run. Edit the config file: [config.json](https://github.com/soixantecircuits/web-recorder/blob/master/config/default.example.json)

When `web-recorder` run and you have raspberry plugged and running on the same network, you should see a command line log indicating that client (raspberry) are connecting.

## Step 2 - Lucca

Install it following this readme: https://github.com/soixantecircuits/lucca
Lucca will help you setup the camera and check which are missing.
Run lucca in a browser or on an iPad.

## Step 3 - Fechty

Install it following this readme: https://github.com/soixantecircuits/fechty
Fechty is a pure admin panel which check connectivity issue and presence of camera. It will help you debugging your installation visually.

## Step 4 - Nuwa
Install it following this readme: https://github.com/soixantecircuits/nuwa
Nuwa grab all the photo recorded from the camera. It stichs them using ffmpeg. If you setup some virtual calibration using Lucca, then Nuwa will apply it before creating the movie.