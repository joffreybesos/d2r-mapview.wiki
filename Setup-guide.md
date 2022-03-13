# Quick start

I've created a zip file with _all_ the files you need in one bundle - the MH, map server and D2 LoD files.
https://mega.nz/file/og1AxKIQ#D6qZulivi3JpOaPA-nmlkV4_P73mS2wpBUJxhjikn3A

Simply:
1. Download and unzip the above link to a folder on your PC
2. Run `serversetup.bat` (only need to run server setup batch file once)
3. Run `d2-mapserver.exe` to start the map server
4. Launch D2R
5. Run `d2r-map-v2.x.x.exe` (which is in the same folder as `d2-mapserver.exe`) to start the map hack

If you get an error message saying it could not connect to the server try re-running d2r-map.exe
If this didn't work for you, follow the more detailed guide below.

If you have any problems in future you can run `serversetup.bat` again which will clear out any temp files.

# Setting up from scratch

This maphack has two programs - a map server (d2-mapserver.exe), and the map hack itself (d2r-map.exe).
You can host the mapserver on a different machine if you wish, but otherwise it's just a program that runs in the background.  
The map server uses very little resources and you won't gain much performance by moving it onto another machine.  

There are two ways to run the map server, the easy way (this page) or using docker, see [DOCKERSERVER.md](https://github.com/joffreybesos/d2-mapserver/blob/master/DOCKERSERVER.md)

## Setup map server (d2-mapserver.exe)

- Download the `d2-mapserver-vxxx.zip` from https://github.com/joffreybesos/d2-mapserver/releases/latest
- Extract the zip file to it's own folder.
- Download the D2 LoD game files - [zip download link](https://mega.nz/file/AhNDgIYY#fGM0RqANpqICodEARRToXbAXt1Yp3JVz5Dk1M8XlZNI).
- Extract the zip file in your `d2-mapserver` folder, it should create a new folder called `game`  
    Your files should look like this:  
![gamefiles](https://user-images.githubusercontent.com/93067706/153535476-125b8e9d-87b8-4968-95ff-40b86d8d3833.png)

- Double click the `startserver.bat` batch file (you should only have to run this _once_ ever)
- Click yes to allow for admin privileges
- Double click the `d2-mapserver.exe` to launch the server.

If you get this prompt, just click 'Allow access'  
![firewall](https://user-images.githubusercontent.com/93067706/153535543-743f28e3-a643-44ac-8ec4-fa13405178df.png)

You should see a window popup with the text `Running on http://localhost:3002`  
![image](https://user-images.githubusercontent.com/93067706/153535861-83e6a6e6-edb0-4444-b981-db0137368110.png)

If you see the above window then the map server is running.  
To verify the mapserver is working, open this URL in your browser <http://localhost:3002/v1/map/12345/2/117/image>  
If the above URL shows a map image, then your server is working correctly!

You can close this black window now, each time you run the d2r-map.exe map hack, this map server will be launched automatically in the background.
However you can still launch `d2-mapserver` yourself if you wish.

## Setup the map hack (d2r-map.exe)

1. Download the latest version <https://github.com/joffreybesos/d2r-mapview/releases/latest>
2. **IMPORTANT**: Save `d2r-map.exe` to the same folder as your `d2-mapserver.exe`**  
Note: With d2-map v2.5.8 you no longer need to configure `settings.ini`  
3. Launch D2 Resurrected
4. Run the `d2r-map.exe` executable
5. Press Ctrl+O in game for options and Ctrl+H for help.

If your mapserver isn't running, then d2r-map should launch it for you.

## Troubleshooting

### Error messages from `d2r-map.exe`

1. When I open `d2-mapserver.exe` a black window shows and quickly disappears.

It means there's a problem with your d2-mapserver, try opening a command prompt and running d2-mapserver that way.  
That will give you a more detailed error message.

2. I get an error message `Public server is down permanently, please remove from settings.ini`

You are still configured to use the old public map server which has been taken down.  
Delete your `settings.ini` file and try again.

3. I had the error `Could also not find d2-mapserver.exe to launch server`

Your d2r-map.exe is not in the same folder as your d2-mapserver.exe, please follow the setup instructions closer.

4. `Timed out reading map from map server`

Check that your map server is running by visiting <http://localhost:3002/v1/map/12345/2/117/image>   
If you see a map image show up in your browser, then your map server is working.  
If you don't then you need to get `d2-mapserver.exe` working.  
Try re-running `d2-mapserver.exe` and see if any errors are listed in the black window that pops up.  
Run the `serversetup.bat` file again, it will clear any temp files.

### Error messages running `d2-mapserver.exe`

If you continually have problems, then you can try running the server with docker, see this guide: [DOCKERSERVER.md](./DOCKERSERVER.md)  
Docker will run slower and isn't the recommended choice but it is more reliable.

1. `"Did not find the Diablo 2 LoD files in the expected location"`
    This means you may have extracted the D2 LOD files incorrectly. In the zip file, the folder is called `Diablo II 1.13c` but it should be `game`
2. `"Error: listen EADDRINUSE: address already in use :::3002"`
    This means you have another instance of the map server running, or some other process using that port on your PC.
    Either kills the other instance of the map server, or use a different port with `set PORT=3003`
3. `"Did not find static files in build folder"` or
4. `"Did not find ./bin/d2-map.exe files"`
    This means somehow those files are missing, restore them from the original zip file
5. `"Server error generating map"`
    If you get this in the browser when testing the server, look at the map server window for more information.
    It's likely a problem with your D2 game files.
