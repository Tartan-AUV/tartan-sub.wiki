# Installing the Tool
We are going to be using this tool to annotate the videos:

[Annotation Tool](https://github.com/ManivannanMurugavel/Yolo-Annotation-Tool-New-.git)

git clone `https://github.com/ManivannanMurugavel/Yolo-Annotation-Tool-New-.git`

`cd Yolo-Annotation-Tool-New-`

You will probably have to install this:
`pip install Pillow`.

# Setting it up

Replace the classes.txt with this:

> Follow the exact order and caps.

`Vet`

`asw`

`dra`

`jia`

# Downloading the video and Generating Images

[Drive link](https://drive.google.com/drive/u/2/folders/14t5AFiSBIkr8ETNFAUTsJQ9d9i1cJFdt)

1. Download a video which doesn't have a folder in Labeled Videos folder. 

2. Make a folder in 

`Yolo-Annotation-Tool-New-/Images/`

`Yolo-Annotation-Tool-New-/Labels/` 

with the same name as video. 

3. Copy the video to `Yolo-Annotation-Tool-New-/Images/NAME_OF_FOLDER_CREATED_IN_STEP_2` 

4. Generate Images from the video (PAY ATTENTION TO VIDEO NAME): 

`ffmpeg -i left_log5.avi -r 2.5 NAME OF VIDEO SMALL CAPS_%04d.jpg`

`ffmpeg -i left_log5.avi -r 2.5 left_log5_%04d.jpg`

# Running the tool.

1. Now run the tool with: `python main.py`

2. It will ask for the folder where all the images are stored. Just put the name of the folder you created in step 2. 

3. It will start loading the images. You can draw bounding boxes with by dragging the mouse. Please look at here to see the exact labels for images [Link to the labels](https://drive.google.com/drive/u/2/folders/1aE6LDj4y2a6qUKNdT0ftyO_DeLdg5sij)

4. Draw the bounding boxes for the classes present. So if 2 objects are present draw 2 boxes. Skip the frames which don't have anything useful. On the top right you can select which label you want to place. 

5. You can delete labels you marked incorrectly. You can also press `Esc` to reinitialize the bounding box.

6. Quit the GUI once you are done.

# Uploading the data:

1. Create a folder with the name of the video in [Labeled Video Drive](https://drive.google.com/drive/u/2/folders/1l35Z3jnKUSQKLn9KLlePfiaB_M9BSM9k)

2. Upload the zip files of `Yolo-Annotation-Tool-New-/Images/left_log5` and `Yolo-Annotation-Tool-New-/Labels/left_log5`

Move to the next video.






