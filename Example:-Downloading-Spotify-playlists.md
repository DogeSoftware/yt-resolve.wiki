## Here's a simple and quick tutorial on how to export your Spotify playlist to YouTube URLs to (for example) download your songs.

**Warning:** This page is for educational purposes only. As said in `README.md`, we do not want to encourage piracy.

1. Go to [TuneMyMusic.com -> Spotify to File](https://www.tunemymusic.com/Spotify-to-File.php).

2. Login into your Spotify account and select the playlist you want to get the URLs for. Remember to unselect/uncheck the "entire library" option if you want to load the playlist from your account and click Next.

3. For the output, use `File` (it can be also called `Export to file`), and select the format to be TXT.

4. Start the process. Once it finishes, you'll get a file called `My Spotify Playlist.txt`. Open that file and copy everything from there to `queries.txt` in the `data` folder.

5. Run the app. Open `start.bat` or `start.sh` depending on your OS.

6. For this step you need [youtube-dl](https://youtube-dl.org/). Open the terminal, `cd` to where you have the app and type `youtube-dl --audio-format best -f bestaudio --batch-file="./result.txt" --max-filesize 8M -c -i`. This will download the songs.

7. Optionally, use [ffmpeg](https://ffmpeg.org/) and [Picard](https://picard.musicbrainz.org/) to convert the songs and tag them. For the best quality and small file sizes, use [opus](https://opus-codec.org/) with a [bitrate of 128kbps](https://wiki.xiph.org/Opus_Recommended_Settings).