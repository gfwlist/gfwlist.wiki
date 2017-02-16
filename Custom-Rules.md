GFWList can't cover everything as expected, due to reasons we have left some rules behind, if you believe these additional rules let you work/surf/play smoothly, consider adding them by yourself!

# Gaming
* Electronic Arts (**Just adding `||akamaihd.net` if you don't want to read below**):

1. `||eaassets-a.akamaihd.net`, `||eaassets01-a.akamaihd.net`, `||eaassets02-a.akamaihd.net`, `||eaassets03-a.akamaihd.net` and `||eaassets04-a.akamaihd.net`. EA uses _Akamai CDN_ to deliver contents, such as by launching **Battlefield 4** you need to open web browser to continue, adding this rule will shorten the loading time.

2. `||origin-a.akamaihd.net` and `||origin-b.akamaihd.net`. EA uses _Akamai CDN_ to deliver Origin contents, such as **Origin client** download, adding this rule will shorten the download time.

# Microsoft Office
TBD

# Streaming
* Twitch:

1. `||hls.ttvnw.net`: Streaming CDN for Twitch (HTTP Live Streaming).

2. `||jtvnw.net`: Static CDN for Justin (Acquired by Twitch in 2014).

3. `||twitch.tv`: Twitch main website.

4. `||live*-ttvnw.akamaized.net`: Akamai CDN for Twitch LIVE.

5. `||vod*-ttvnw.akamaized.net`: Akamai CDN for Twitch VOD.

_4 and 5 can be condensed into ||akamaized.net but beware of bandwidth outage_