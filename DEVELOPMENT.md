Here is how to build a video file with a static image:

```sh
$ ffmpeg -loop 1 -i cover.jpg -i audio.mp3 -c:v libx264 -tune stillimage -c:a aac -b:a 192k -pix_fmt yuv420p -shortest output.mp4
```
```sh
$AUDIO_FILE="audio.mp3"
$IMAGES_DIR="images"
ffmpeg -framerate 1/5 -pattern_type glob -i "$IMAGES_DIR/*.jpg" -i "$AUDIO_FILE" \
  -vf "scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,format=yuv420p" \
  -c:v libx264 -r 30 -c:a aac -b:a 192k -shortest output.mp4
```