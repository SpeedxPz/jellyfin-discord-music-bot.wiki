# Available Bot Command
These are the available command for using the bot:
| Command | Parameters | Description |
| -------- | ----- | ----- |
| ``/summon`` | - | Bot will join your current voice channel |
| ``/disconnect`` | - | Bot will disconnect from your channel and clear the queue |
| ``/help`` | - | Display help screen and link for repoting bug |
| ``/play`` | name*, type, mode, position  | Search for an item on your Jellyfin instance and enqueue the track |
| ``/stop`` | - | Stop playing the track and clear all track in queue |
| ``/pause`` | - | Toggle the pause and play state |
| ``/playing`` | - | Print the current playing song detail (This will keep update for 5 minutes) |
| ``/queue`` | page | Print the list of tracks in queue (This will keep update for 5 minutes) |
| ``/remove`` | track_no | Remove the track from queue using track number from ``/queue`` command |
| ``/random`` | count | Enqueues a random selection of tracks to your queue |
| ``/next`` | - | Skip current playing and go to next song in the queue |
| ``/previous`` | - | Skip current playing and go back to previous song in the queue |
| ``/go`` | track_no | Skip current playing and go to the specific track number in the queue |
| ``/status`` | - | Display the bot status and Jellyfin server information |
| ``/playyt`` | name*, type, mode, position | Search for an item from youtube and enqueue the track. Name parameter can be keyword or URL of video or playlist|

# Command Details
## /Play ``name`` ``type (optional)`` ``mode (optional)`` ``position (optional)``
