## Spotify Driver
To connect Polytunes to Spotify, the process is a little complicated because of it's OAuth. This guide, as it stands, is the *most manual way possible* of connecting Spotify so apologies for the ridiculous steps involved. It can only get better from here.

### Requirements
To configure the Spotify driver, we have three required variables:

* `SPOTIFY_CLIENT_ID` or `--spotify-client-id`.
* `SPOTIFY_CLIENT_SECRET` or `--spotify-client-secret`.
* `SPOTIFY_REFRESH_TOKEN` or `--spotify-refresh-token`.

### Client ID and Secret
To get the client ID and secret, navigate to the Spotify developers portal and create a new application