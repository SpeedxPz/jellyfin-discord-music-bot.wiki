# How to enable the YouTube playback feature
In order to enable youtube playback, You will need the YouTube API Key to do this     
This short guide will guide you through the process of setting up the Youtube playback

## Step 1: Get Your API Key
This step requires you, to enable API access on your Google account

### Step 1.1: Creating Google Cloud Project
Go to https://console.cloud.google.com/projectcreate and input the project name (this has to be unique) and press the ``Create`` button


![image](https://pic.4th.in/images/2023/06/08/01.png)

The creating process should take a few minutes, After that you will greet with the ``Project Dashboard``

### Step 1.2: Enable the Youtube Data API v3
On the side menu choose ``APIs & Services``.     
After that you will see the ``APIs & Services`` page, Then click the ``+ ENABLE APIS AND SERVICES``
     
Search for ``Youtube Data API``     
![image](https://pic.4th.in/images/2023/06/08/02.png)

Click ``ENABLE`` and wait for process to be finished     
![image](https://pic.4th.in/images/2023/06/08/03.png)

### Step 1.3: Creating API Key
After you enabled the ``Youtube Data API v3`` you need to create the API Key to be able to access this API
     
Go to ``APIs & Service > Credentials``     
![image](https://pic.4th.in/images/2023/06/08/04.png)
      
Click ``+ CREATE CREDENTIALS > API Key`` and you will get the API Key, Save this for later on     
![image](https://pic.4th.in/images/2023/06/08/APIKEY.png)

## Step 2: Enable the YouTube Feature on Bot
You need to enable the YouTube feature by enter the Environment Variable for the bot

| Variable | Value | Description |
| -------- | ----------- | ------- |
| YOUTUBE_ENABLED | true | Enable the youtube support
| YOUTUBE_SEARCH_API_KEY | **xxxxxxxxxxxxxxxxx** | Your API Key from step 1