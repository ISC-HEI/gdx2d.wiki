Setup

Open Broadcaster software 
Game capture mode, no stretch to screen
Encoding x264, use cbr, max bitrate 100 mb, no padding, no custom buffer
Video 60 fps
Advanced -> x264 cpu preset ultrafast, encoding profile high

Convert the result .flv to mp4 using ffmpeg with following settings:

    ffmpeg -i "all_shaders.flv" -c:v libx264 -preset slow -pix_fmt yuv420p -profile:v high -filter:v:0 "crop=1280:720:640:360" -c:a copy all_shaders2.mp4

to crop the resulting image to 720p resolution

Resulting mp4 files edited with Microsoft Movie maker...
