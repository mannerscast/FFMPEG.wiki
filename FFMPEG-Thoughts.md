# FFMPEG THOUGHTS
This is a place to keep things I'm learning about FFMPEG so I don't have to learn them all over again every time!
## STANDARD FFMPEG ENCODE
This is for the standard FFMPEG encode that I use all the time.

`ffmpeg -i [inputMovie] -c:v libx264 -pix_fmt yuv420p -f mp4 [output].mov`

## CHANGE THE SIZE
Change the framesize to something different.

**1920x1080**

`ffmpeg -i [inputMovie] -s 1920x1080 -c:v libx264 -pix_fmt yuv420p -an -f mp4 [output].mov`

**1280x720**

`ffmpeg -i [inputMovie] -s 1280x720 -c:v libx264 -pix_fmt yuv420p -an -f mp4 [output].mov`

## REMOVE AUDIO
Encode video but remove the audio.

`ffmpeg -i [inputMovie] -c:v libx264 -pix_fmt yuv420p -an -f mp4 [output].mov`

## QUICKLY SEEK TO FRAME AND SAVE A STILL
Placing the `-ss` before the _Input_ information gets to the correct frame instantaneously instead of spending time running through the movie frame by frame.

`ffmpeg -ss 00:01:00 -i [inputMovie] -frames:v 1 [output].jpg`