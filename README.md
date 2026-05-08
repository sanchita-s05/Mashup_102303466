# YouTube Mashup Generator in Python

====================================

* **Assignment:** Assignment-7 (Mashup)
* **Author:** Sanchita Sharma
* **Roll Number:** 102303466

---

## About the Project

This project is a Python-based **YouTube Mashup Generator** that automates the creation of audio mashups.

The program fetches multiple videos of a given artist from YouTube, processes their audio, trims each clip to a fixed duration, and combines them into one continuous mashup file.

Additionally, the system includes a **web-based interface**, allowing users to generate mashups easily through a browser and receive the final audio file.

---

## Features

* Automatic video fetching from YouTube
* Audio extraction from downloaded videos
* Custom duration trimming for each clip
* Seamless merging of multiple audio clips
* Simple and user-friendly workflow
* Optional web interface for online usage

---

## Installation (User Manual)

1. Ensure **Python 3** is installed on your system.

2. Install the required dependencies:

   * yt-dlp
   * pydub
   * flask
   * python-dotenv

3. Use the following command to install all dependencies:

   ```
   pip install yt-dlp pydub flask python-dotenv
   ```

---

## Usage

Run the script using the command below:

```
python 102303466.py "<SingerName>" <NumberOfVideos> <AudioDuration> <OutputFileName>
```

### Example:

```
python 102303466.py "AP Dhillon" 20 25 mashup.mp3
```

### What the Program Does:

* Downloads the specified number of videos
* Converts videos into audio format
* Extracts the desired duration from each clip
* Combines all clips into a single mashup file

---

## Author

**Sanchita Sharma**
Roll Number: 102303466
