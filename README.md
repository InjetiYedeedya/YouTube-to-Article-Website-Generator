<img width="1912" height="902" alt="Screenshot 2026-04-13 135245" src="https://github.com/user-attachments/assets/021db224-5004-44ef-96a8-3983e888d7aa" />




---

# YouTube to Article Website Generator

This project converts a YouTube video into a complete website. It takes a video link, extracts the transcript, converts it into a structured article, and then generates HTML CSS and JS files automatically.

## What this project does

* Takes a YouTube URL as input
* Extracts the video transcript
* Converts the transcript into a professional blog style article
* Generates a full website with HTML CSS and JS
* Allows downloading the website as a zip file
* Shows a preview of the generated HTML

## Technologies used

* Streamlit for UI
* LangChain for pipeline handling
* Groq LLM for fast generation
* YouTubeLoader for transcript extraction
* Python for backend logic

## How it works

1 Enter a YouTube link in the input box
2 The app checks if the video is long or short
3 For long videos it summarizes step by step
4 For short videos it directly converts transcript into article
5 The article is passed to a prompt that generates website code
6 HTML CSS and JS files are created
7 Files are zipped and available for download

## Project structure

* app.py main application file
* index.html generated website file
* style.css styling for website
* script.js javascript for website
* website.zip downloadable output

## Setup instructions

1 Clone the repository

2 Install dependencies

pip install -r requirements.txt

3 Create a .env file and add your Groq API key

GROQ_API_KEY your_api_key_here

4 Run the app

streamlit run app.py

## Usage

* Open the app in browser
* Paste any YouTube video link
* Click on Generate Website
* Download the zip file
* Open index.html to view the website

## Features

* Handles long videos using recursive summarization
* Retry mechanism for rate limits
* Clean article formatting
* Automatic website generation
* Simple and interactive UI

## Limitations

* Transcript must be available
* Works best with English or Telugu videos
* Depends on API limits

## Future improvements

* Add support for more languages
* Improve UI design
* Add theme selection
* Deploy as a hosted web app


