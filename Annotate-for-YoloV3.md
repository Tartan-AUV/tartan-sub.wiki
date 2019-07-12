# Installing the Tool
We are going to be using this tool to annotate the videos:

[Annotation Tool](https://github.com/ManivannanMurugavel/Yolo-Annotation-Tool-New-.git)

`https://github.com/ManivannanMurugavel/Yolo-Annotation-Tool-New-.git`

`cd Yolo-Annotation-Tool-New-`

You will probably have to install this:
`pip install Pillow`.

# Setting it up

Replace the classes.txt with this:

`Vet`

`asw`

`dra`

`jia`

# Downloading the video and Generating Images

[Drive link](https://drive.google.com/drive/u/2/folders/14t5AFiSBIkr8ETNFAUTsJQ9d9i1cJFdt)

1. Download a video which doesn't have a folder in LabeledVideos folder. 

2. Make a folder in `Yolo-Annotation-Tool-New-/Images/``Yolo-Annotation-Tool-New-/Labels/` and  with the same name as video. 

3. Copy the video to `Yolo-Annotation-Tool-New-/Images/NAME_OF_FOLDER_CREATED_IN_STEP_2` 

4. Generate Images from the video: `ffmpeg -i left_log5.avi -r 2.5 output_%04d.jpg`

# Running the tool.




