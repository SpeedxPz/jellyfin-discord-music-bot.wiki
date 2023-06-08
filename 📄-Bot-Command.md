# Available Bot Command
These are the available command for using the bot:
| Command | Parameters | Description |
| -------- | ----- | ----- |
| [``/summon``](#summon) | - | Bot will join your current voice channel |
| [``/disconnect``](#disconnect) | - | Bot will disconnect from your channel and clear the queue |
| [``/help``](#help) | - | Display help screen and link for reporting bug |
| [``/play``](#play) | name, type, mode, position  | Search for an item on your Jellyfin instance and enqueue the track |
| [``/stop``](#stop) | - | Stop playing the track and clear all track in queue |
| [``/playyt``](#playyt) | name, type, mode, position | Search for an item from youtube and enqueue the track. The name parameter can be a keyword or URL of a video or playlist|
| [``/pause``](#pause) | - | Toggle the pause and play state |
| [``/playing``](#playing) | - | Print the current playing song detail (This will keep updating for 5 minutes) |
| [``/queue``](#queue) | page | Print the list of tracks in the queue (This will keep updating for 5 minutes) |
| [``/remove``](#remove) | track_no | Remove the track from queue using track number from ``/queue`` command |
| [``/random``](#random) | count | Enqueues a random selection of tracks to your queue |
| [``/next``](#next) | - | Skip the current playing and go to the next song in the queue |
| [``/previous``](#previous) | - | Skip the current playing and go back to the previous song in the queue |
| [``/go``](#go) | track_no | Skip current playing and go to the specific track number in the queue |
| [``/status``](#status) | - | Display the bot status and Jellyfin server information |


# Command Details
## /play
Searching for tracks on Jellyfin instance (Auto Complete) and enqueue the track to the playing queue
this command requires Jellyfin instance and environment variable ``JELLYFIN_ENABLED`` set to true

**Auto Complete Prefix Icon**
| Icon | Description
| --- | --- |
| ♫ | Track |
| 🎶 | Album |
| 🎧 | Playlist |

**Command Parameters**
| Parameter Name | Required | Validation | Default | Description
| -------- | -------- | -------- | -------- | ---------- |
| name | yes | A string |  | Name of track/album/playlist you want to play
| type | no | Audio/AudioAlbum/Playlist |Audio | Specific the media type (Audio, Album, Playlist)
| mode | no | Normal/Shuffle | Normal | If choose ``Shuffle`` the track Album/Playlist will be shuffled before add to the play queue (Only works on Album/Playlist)
| position | no | EndOfQueue/PlayNext | EndOfQueue | If ``PlayNext``is chose, Track from this command will be queued next to the current playing track

## /random
Enqueue a random selection of tracks from the Jellyfin instance to your queue 
this command requires Jellyfin instance and environment variable ``JELLYFIN_ENABLED`` set to true

**Command Parameters**
| Parameter Name | Required | Validation | Default | Description
| -------- | -------- | -------- | -------- | ---------- |
| count | no | A number | 20 | count of track you want

## /playyt
Searching for videos on youtube (Auto Complete) or specific the youtube link and enqueue the track to the playing queue
this command require Youtube Data API v3 API Key and environment variable ``YOUTUBE_ENABLED`` set to ``true`` and ``YOUTUBE_SEARCH_API_KEY`` 

**Auto Complete**     
Auto completed feature only search the videos and not searching the playlist

**Supported youtube link format**     
When using a link you have to choose the type parameter correctly
| Youtube Link Format | Type
| --- | --- |
| https://www.youtube.com/watch?v=XXXXXXXXXX | Audio |
| https://www.youtube.com/playlist?list=XXXXXXXXXXXXX | Playlist |
| https://www.youtube.com/watch?v=XXXXXXXX&list=XXXXXXXXX | Audio/Playlist |

**Command Parameters**
| Parameter Name | Required | Validation | Default | Description
| -------- | -------- | -------- | -------- | ---------- |
| name | yes | A string | | Name of the video or youtube supported link above
| type | no | Audio/Playlist | Audio | If you input the playlist link in the ``name`` parameter you have to specify this otherwise bot will treat the link as a videos link
| mode | no | Normal/Shuffle | Normal | If choose ``Shuffle`` the track in the playlist will be shuffled before add to the play queue (Only work on the playlist)
| position | no | EndOfQueue/PlayNext | EndOfQueue | If ``PlayNext``is chose, Track from this command will be queued next to the current playing track

## /summon
Summon the bot into your current voice channel (You must be in the voice channel first to use this command)



## /disconnect
Disconnect the bot from the voice channel

## /help
Just the link to this repository and the link for creating the issue

## /stop
Stop playing the track and clear all tracks in the queue

## /pause
Toggle between pause state and resume playing

## /playing
Show what track is playing and keep updating the track and play progress (Information update only lasts for 5 minutes)

## /queue
Show the tracklist in the queue and keep updating the progress and tracklist (Information update only lasts for 5 minutes)

**Command Parameters**
| Parameter Name | Required | Validation | Default | Description
| -------- | -------- | -------- | -------- | ---------- |
| page | no | A number | *Current Playing Page | queue page number

## /remove
Remove track from the queue using the track number you get from the ``/queue`` command

**Command Parameters**
| Parameter Name | Required | Validation | Default | Description
| -------- | -------- | -------- | -------- | ---------- |
| track_no | yes | A number |  | track number to remove

## /next
Skip current playing and start playing the next track

## /previous
Skip current playing and start playing the previous track

## /go
Skip current playing and go to the specific track
**Command Parameters**
| Parameter Name | Required | Validation | Default | Description
| -------- | -------- | -------- | -------- | ---------- |
| track_no | yes | A number |  | track number to start playing

## /status
Display bot's current status, service information, version