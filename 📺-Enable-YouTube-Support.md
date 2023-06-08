# How to enable YouTube playback feature
In order to enable the youtube playback, You will need the YouTube API Key to do this     
This short guide will guide you through the process of setting up the Youtube playback

## Step 1: Get Your API Key
This step requires you, to enable the API access on your google account

### Step 1.1: Creating Google Cloud Project
Go to https://console.cloud.google.com/projectcreate and input the project name (this has to be unique) and press the ``Create`` button


![image](https://pic.4th.in/images/2023/06/08/01.png)

The creating process should take a few minutes, After that you will greet with ``Project Dashboard``

### Step 1.2: Enable the Youtube Data API v3
On the side menu choose ``APIs & Services``.     
After that you will see the ``APIs & Services`` page, Then click the ``+ ENABLE APIS AND SERVICES``
     
Search for ``Youtube Data API``     
![image](https://pic.4th.in/images/2023/06/08/02.png)

Click ``ENABLE`` and wait process to be finished     
![image](https://pic.4th.in/images/2023/06/08/03.png)

### Step 1.3: Creating API Key
After you enabled the ``Youtube Data API v3`` you need to create the API Key to be able to access this API
     
Go to ``APIs & Service > Credentials``     
![image](https://pic.4th.in/images/2023/06/08/04.png)
      
Click ``+ CREATE CREDENTIALS > API Key`` and you will get the API Key, Save this for later on     
![image](https://pic.4th.in/images/2023/06/08/APIKEY.png)

## Step 2: Enable the YouTube Feature on Bot
You need to enable YouTube feature by specific the Environment Variable for bot

| Variable | Value | Description |
| -------- | ----------- | ------- |
| YOUTUBE_ENABLED | true | Enable the youtube support
| YOUTUBE_SEARCH_API_KEY | **xxxxxxxxxxxxxxxxx** | Your API Key from step 1