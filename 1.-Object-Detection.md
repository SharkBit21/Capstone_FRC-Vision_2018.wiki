
'Sup.

## Let's Begin

The fist objectives are thus:

1. Start a Video Stream
2. Grab picture from stream
3. Blur Image


[[/images/Picture1.png|width=400px|height=300px]]

## Step 1: Get Picture / Blur Image

Import Numpy, CV2

Create a basic while loop to start the process like this:



### Capture
`vid_Stream = cv2.VideoCapture(0)` 

* `cv2.VideoCapture(0)` will capture video from a video camera on your system. It 0 indicates the number choice, 0 being the first, 1 being the second ect. ect.
* the vid_Stream variable now holds data representing the raw image. Next we will need to read into a variable we can use

`cube_Picture = vid_stream.read()`

* This will capture a singular image from the video stream. Now we are read to manipulate the image.

### Blur

`cube_picture  = cv2.GaussianBlur(cube_picture, (21,21),0)`



