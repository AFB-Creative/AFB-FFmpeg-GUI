# AFB-FFmpeg-GUI  

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)  
[![GitHub Release](https://img.shields.io/github/v/release/AFB-Creative/AFB-FFmpeg-GUI)](https://github.com/AFB-Creative/AFB-FFmpeg-GUI/releases)  
[![GitHub contributors](https://img.shields.io/github/contributors/AFB-Creative/AFB-FFmpeg-GUI)](https://github.com/AFB-Creative)

## Table of Contents  

- [Overview](#overview)  
- [Features](#features)  
- [Installation](#installation)  
- [Usage](#usage)  
- [Contributing](#contributing)  
- [License](#license)  
- [Contact](#contact)  
- [Changelog](#changelog)  
- [Additional notes](#additional-notes)  

---

## Overview  

**AFB-FFmpeg-GUI** (aka *AFB FFmpeg Video to Image Sequence GUI*) is a simple graphical interface to speed up FFmpeg video to image sequence conversions.

### Key Benefits:  

- No need to understand or remember FFmpeg code  
- No need to type code manually or to use Command Prompt or Power Shell
- Speeds up video to image conversion process

---

## Features  

- Simple input file and output folder selection
- Automatic naming from input file by default
- Several key FFmpeg options (image type, FPS, etc.) included in easy-to-use drop-down lists
- Sequence can be trimmed as required
- Video metadata and preview image shown
- Generated FFmpeg command can be copied for editing and/or use elsewhere

---

## Installation  

### Prerequisites  
- Python 3 (default libraries only)

### Steps  

1. Clone the repository:  
    ```bash  
    git clone https://github.com/AFB-Creative/AFB-FFmpeg-GUI.git  
    ```  
2. Navigate to the directory:  
    ```bash  
    cd AFB-FFmpeg-GUI  
    ```  
3. Start the application:  
    ```bash  
    python afb-ffmpeg-gui.py 
    ```
    (Alternatively, there is a afb-ffmpeg-gui.bat file in the folder, which you could use to run the GUI.)

---

## Usage

![GUI operation GIF](images/AFB-FFmpeg-GUI_sm.gif "Animated GIF of the GUI in operation")   

The GUI is designed to be user-friendly and guide you through the process step by step.
1. Click on the "*File*" button to select a video file; alternatively, type/paste the video path into the entry field and click "*Process file manually*"  (see example image above)
    - The file will be automatically processed to generate a preview image (the middle of the clip) and capture metadata, and the options section will appear if successful
    - The "*Auto folder name*" option is selected by default; this will fill the "*Output folder*" entry field with an "image-seq" subfolder path generated from the input file, like this: *Drive:/Path/to/input-folder/image-seq/input-file-name-stem* (see example image below)
    - The "*Auto file name*" option is selected by default; this will change the default "*Output file name*" ("image") to the input file name stem (see example image below)

![GUI layout screenshot](images/AFB-FFmpeg-GUI-screenshot-01.png "Screenshot of the initial GUI layout")  

2. If needed, enter/edit the desired "Output folder", or click on the "Folder" button to select a different folder manually
    - Typed folder paths do not need to exist - they will be created at runtime - but they do need to be possible!
    - Note that incomplete paths will be assumed to be relative to the input folder (e.g. "*folder-name*" will be corrected to "*Drive/Path/to/input-folder/folder-name*")
3. If needed, enter/edit the desired "*Output file name*"
    - File name can be blank - output images will be named by just their frame number
    - Do not include image number placeholders or file extensions, these are added automatically

![GUI options screenshot](images/AFB-FFmpeg-GUI-screenshot-02.png "Screenshot of the GUI after file selection")

4. Select desired options:
    - *Image format* - output file type
        - png by default
        - currently no custom option to avoid errors (if more options are desired, raise an issue or add to the code yourself!)
    - *FPS* - output frames per second rate
        - automatic from input by default
        - typing is allowed (numbers only!) but be careful as it may cause issues
    - *Scale* - multiplier on input height and width
        - 1.0 by default
        - typing is allowed (numbers only!) but be careful, small changes can have a big effect and cause FFmpeg to crash
    - *Suffix separator* - symbol before file numbers
        - underscore by default
        - currently no custom option to avoid errors (if more options are desired, raise an issue or add to the code yourself!)
    - *Pad numbers* - whether to ad leading zeros to file numbering (e.g. 002.png instead of 2.png)
        - on by default, for easier file organisation
    - *Overwrite files* - whether to overwrite existing files with same name
        - on by default
        - enables a pre-run check of file existence rather than using the FFmpeg "-overwrite" flag because FFmpeg always overwrites when creating sequences
    - *Trim clip* - select this to reveal options for trimming the clip
        - by Frame (default) or time stamp (possibly easier on long videos)
        - Choose start frame/time and end frame/time
        - *Number files from trim start frame instead of from 1* (e.g. start 0050 instead of 0001) – off by default but handy if you only need a section of the footage and need to match frame numbers later on

![FFmpeg command screenshot](images/AFB-FFmpeg-GUI-screenshot-03.png "Screenshot of the GUI after generating command with default settings")

5. Click the "*Make FFmpeg command*"
    - The generated code can be copied using the button below in case you want to use it elsewhere or expand it with options not available here

![Expanded FFmpeg command screenshot](images/AFB-FFmpeg-GUI-screenshot-04.png "Screenshot of the GUI after generating command with more complex settings")

6. Click "*Run FFmpeg*"
    - Click the "*View files*" button to open the output folder in Explorer

![Successful operation screenshot](images/AFB-FFmpeg-GUI-screenshot-05.png "Screenshot of the GUI after successful operation")


---

## Contributing  

I am not going to expand this project much more because it suits my needs as is, so I am not in need of contributions at this time. However, I do appreciate anyone taking the time to look so if you wish to discuss a possible contribution, please contact me per the details below.
 

---

## License  

This project is licensed under the [GPL v3 License](https://www.gnu.org/licenses/gpl-3.0).

---

## Contact  

For support or enquiries, raise a Github issue or reach out to:  
Antony – [346846042+AFB-Creative@users.noreply.github.com ](mailto:346846042+AFB-Creative@users.noreply.github.com )  
Project Link: [https://github.com/AFB-Creative/AFB-FFmpeg-GUI](https://github.com/AFB-Creative/AFB-FFmpeg-GUI)  

---

## Changelog  

- **v0.8.0** (04/12/2026 *[PR 8](https://github.com/AFB-Creative/AFB-FFmpeg-GUI/pull/8)*) – Added cancel button for longer operations; updated the readme; added screenshots; fixed a couple of things and cleaned up a bit.
- **v0.7.0** (25/11/2026 *[PR 7](https://github.com/AFB-Creative/AFB-FFmpeg-GUI/pull/7)*) – Added button to copy the generated FFmpeg command to the clipboard for use elsewhere.
- **v0.6.0** (24/11/2026 *[PR 6](https://github.com/AFB-Creative/AFB-FFmpeg-GUI/pull/6)*) – Added trimming and other options; adjusted layout and more.
- **v0.5.0** (18/11/2026 *[PR 5](https://github.com/AFB-Creative/AFB-FFmpeg-GUI/pull/5)*) – Simplified controls and resetting; added more options and button to view created files; fixed issue of tool not working with typed input path.  
- **v0.4.0** (07/11/2026 *[PR 4](https://github.com/AFB-Creative/AFB-FFmpeg-GUI/pull/4)*) – Moved FFmpeg operation to separate thread to prevent freezing on longer files; also added progress bar.  
- **v0.3.0** (04/11/2026 *[PR 3](https://github.com/AFB-Creative/AFB-FFmpeg-GUI/pull/3)*) – Added Metadata display and preview image generation.  
- **v0.2.0** (02/11/2026 *[PR 2](https://github.com/AFB-Creative/AFB-FFmpeg-GUI/pull/2)*) – Added basic FFmpeg functionality and more options; Made GUI appear in center of screen; added BAT file.  
- **v0.1.0** (29/10/2026 *[PR 1](https://github.com/AFB-Creative/AFB-FFmpeg-GUI/pull/1)*) – Initial upload with basic layout idea and no real funcionality.  

---

## Additional Notes  

- I made this GUI mainly to practice using Python &amp; Tkinter while making video conversion slightly faster/easier for my other work, so I won't expand it much further (e.g. to do image to video). 
- There are several more comprehensive GUI frontends for FFmpeg available out there already so if you need extra functionality try some of those.
- I hope the GUI is relatively platform-agnostic, but I have only tested it on Windows so I can't be sure!

---