If you have paid for this maphack you have been scammed!

# Quick start

I've created a zip file with _all_ the files you need in one bundle - the MH, map server and D2 LoD files.
https://mega.nz/file/QkFXnazS#zV0LUpTPtSHK8KQBYusWXvQq7M8LOxeQnVPo1D-q8FY
https://www.mediafire.com/file/d1amapua5kf5jki/d2-mapserver-v14-full.zip/file (mirror)

Simply:
1. Unzip to a folder on your PC, make sure the path does not have non-english characters
2. Run `serversetup.bat` (only need to do once ever)
3. Run `d2-mapserver.exe` and wait for it to say `Running http://localhost:3002`, but if a window just flashes, [follow this guide instead](https://github.com/joffreybesos/d2r-mapview/wiki/Run-map-server-from-source-code)
4. Launch D2R
6. Run `d2r-map-v2.8.1.exe`

If you are still having problems share your log.txt in the #help channel on discord.

# Running map server from source

If you have having problems with the map server, try this guide <https://github.com/joffreybesos/d2r-mapview/wiki/Run-map-server-from-source-code>


# Setting up from scratch

This maphack has two programs - a map server (d2-mapserver.exe), and the map hack itself (d2r-map-v2.8.1.exe).
You can host the mapserver on a different machine if you wish, but otherwise it's just a program that runs in the background.  
The map server uses very little resources and you won't gain much performance by moving it onto another machine.  

Only follow this process if the quick start guide above didn't work, and the [run from source guide](https://github.com/joffreybesos/d2r-mapview/wiki/Run-map-server-from-source-code) didn't work.

## Setup map server (d2-mapserver.exe)

Only follow this process if the quick start guide above didn't work, and the [run from source guide](https://github.com/joffreybesos/d2r-mapview/wiki/Run-map-server-from-source-code) didn't work.

- Download the `d2-mapserver-vxxx.zip` from https://github.com/joffreybesos/d2-mapserver/releases/latest
- Extract the zip file to it's own folder.
- Download the D2 LoD game files
- Extract the zip file in your `d2-mapserver` folder, it should create a new folder called `game`  
    Your files should look like this:  
![gamefiles](https://user-images.githubusercontent.com/93067706/153535476-125b8e9d-87b8-4968-95ff-40b86d8d3833.png)

- Double click the `setupserver.bat` batch file (you should only have to run this _once_ ever)
- Click yes to allow for admin privileges
- Double click the `d2-mapserver.exe` to launch the server.

If you get this prompt, just click 'Allow access'  
![firewall](https://user-images.githubusercontent.com/93067706/153535543-743f28e3-a643-44ac-8ec4-fa13405178df.png)

You should see a window popup with the text `Running on http://localhost:3002`  
![image](https://user-images.githubusercontent.com/93067706/153535861-83e6a6e6-edb0-4444-b981-db0137368110.png)

If you see the above window then the map server is running.  
To verify the mapserver is working, open this URL in your browser <http://localhost:3002/v1/map/12345/2/117/image>  
If the above URL shows a map image, then your server is working correctly!

In the future, you don't need to run this map server manually, it will launch in the background when you laun
However you can still launch `d2-mapserver` yourself if you wish.

## Setup the map hack (d2r-map.exe)

1. Download the latest version <https://github.com/joffreybesos/d2r-mapview/releases/latest>
2. **IMPORTANT**: Save `d2r-map.exe` to the same folder as your `d2-mapserver.exe`**  
3. Launch D2 Resurrected
4. Run the `d2r-map-v2.x.x.exe` executable
5. Press Ctrl+O in game for options and Ctrl+H for help.

If your mapserver isn't running, then d2r-map should launch it for you.

# Troubleshooting

Troubleshooting has moved to this page: <https://github.com/joffreybesos/d2r-mapview/wiki/Troubleshooting>