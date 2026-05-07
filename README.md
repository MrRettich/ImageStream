# Image Stream
a small artsy image-stream / flicker thing for a browser. random images flash by, sometimes a video, sometimes a glitch, with a julia-fractal overlay that fades in and out.

made for installations / background screens / just having something weird on a wall.

## run
just open random_stream_simple.html in a browser. no build, no install.

works offline-ish — needs internet to actually fetch images and videos.

## controls
the small HUD bottom-left has:

themes - comma-separated keywords. images get fetched for these. type new ones live, the next image will use them.
crossfade - soft fade between images vs. hardcut. default: hardcut.
fractal - the julia-set overlay. fades in and out on its own.
video - sometimes show a video clip instead of an image.
speed - base time per frame in seconds. randomized a bit around it.
keyboard:

space — pause
g - toggle crossfade
f - toggle fractal
v - toggle video
m - hide / show the HUD

## sources
images come from:

loremflickr - keyword-based stock photos
picsum - occasional random photo
videos come from google's public sample bucket and media.w3.org. all free to use.

if you want different videos, edit the VIDEOS array at the top of the script.

## tweaking
most things are inline magic numbers near the top of the <script> tag. glitch/rgb-shift probability, video chance, fractal opacity, the julia constants — all sitting there waiting to be changed. it's that kind of file.

## license
do whatever you want with it.