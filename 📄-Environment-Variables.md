This Discord bot allows configuration via environment variables.
Environment variables are usually configured in different way depending on your operating system.
If you use Docker, you can even pass environment variables without registering them on your host machine.
If you don't run Docker, simply configure your environment variables in the following format in an ``.env`` file inside the project folder:

```env
KEY=VALUE
KEY2=VALUE2
```

# Available Variables
These are the available variables for configuration:
| Variable | Required | Default | Validation | Usage |
| -------- |--------- | ---------- | ---------- | ----- |
| ``PORT`` | no       | 3000 | Must be a number, must be higher than 0 | Can be used for adjusting the web server port |
| ``UPDATER_DISABLE_NOTIFICATIONS`` | no | true | ``true`` / ``false`` | If disabled, the application will search for a new version each 2 hours on GitHub. If you do not have a connection active to outside, or you don't want to get notified, set this variable to ``true`` |
| ``DISCORD_CLIENT_TOKEN`` | yes | | A string | The Discord secret token you get from the installation guide |
| ``JELLYFIN_SERVER_ADDRESS`` | yes (JELLYFIN_ENABLED) |  | The Jellyfin server address, must start with ``http://`` or ``https://`` | This is your Jellyfin server. The bot will communicate with the API of your server |
| ``JELLYFIN_AUTHENTICATION_USERNAME`` | yes (JELLYFIN_ENABLED) | | A string | The username of your bot account. It is recommended, that you create an account only for this bot for security reasons |
| ``JELLYFIN_AUTHENTICATION_PASSWORD`` | yes (JELLYFIN_ENABLED) | | A string | The password of your bot account. |
| ``JELLYFIN_INTERNAL_IMAGE_ENABLED`` | no | false | ``true`` / ``false`` | If enabled, the track's album cover will display. But this will expose your jellyfin server address, If your jellyfin server is public on the internet you can enable this |
| ``LOG_LEVEL`` | no | LOG | ``ERROR``, ``WARN``, ``LOG``, ``DEBUG``, ``VERBOSE`` | The application log level. ``DEBUG`` and ``VERBOSE`` are normally not recommended, as they clutter your logs. Can be useful if you want to debug your bot. |
| ``ALLOW_EVERYONE_FOR_DEFAULT_PERMS`` | no | false | ``true`` / ``false`` | If set to true, the application commands will be available to everyone on new servers. This does not work for existing servers. |
| ``JELLYFIN_ENABLED`` | no | true | ``true`` / ``false`` | If set to true, This bot will connect to jellyfin library and ``/play``, ``/random`` command will available
| ``YOUTUBE_ENABLED`` | no | false | ``true`` / ``false`` | If set to true, Bot will able to play music from youtube video and playlist via ``/playyt`` command (To enable this YOUTUBE_SEARCH_API_KEY is required!)
| ``YOUTUBE_SEARCH_API_KEY`` | yes (YOUTUBE_ENABLED) | | A string |[YouTube Data API v3 (ApiKey)](https://console.cloud.google.com/apis/library/youtube.googleapis.com)
| ``YOUTUBE_APIS_BASE_URL`` | no | https://www.googleapis.com/youtube/v3/ | A string | Youtube Data API v3 base endpoint
| ``CACHE_PATH`` | no | ./cache | A path string | Path for cache music data to be stored (Youtube)