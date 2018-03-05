
'Sup.

## Let's Begin

Take a picture of the thing you are trying to see with a computer. Like this one below.

[[/images/Picture1.png|width=400px|height=300px]]

## Step 1: Get Picture / Blur

Inside your program, you will first need to capture the image

### Capture
`vid_Stream = cv2.VideoCapture(0)` 

The `cv2.VideoCapture(0)` will capture video from a video camera on your system. It 0 indicates the number choice, 0 being the first, 1 being the second ect. ect.

the vid_Stream variable now holds data representing the raw image. Next we will need to read into a variable we can use

`cube_Picture = vid_stream.read()`

This capture a picture from the video stream. 

