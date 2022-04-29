If you have paid for this maphack you have been scammed!

# Quick start

I've created a zip file with _all_ the files you need in one bundle - the MH, map server and D2 LoD files.
https://mega.nz/file/Y4klhKxK#GVRq9AXRu0X8QHz4jAd9KTPfOdnVEEZ1RfQJjuuAnwk
https://www.mediafire.com/file/7w3wl2ygirmf138/d2-mapserver-v11-full.zip/file (mirror)

Simply:
1. Unzip to a folder on your PC, make sure the path does not have non-english characters
2. Run `serversetup.bat` (only need to do once ever)
3. Run `d2-mapserver.exe` wait for it to say `Running http://localhost:3002` 
4. Launch D2R
5. Start a game with any _offline_ character.
6. Run `d2r-map-v2.8.0-BETA.exe`
7. The map hack should appear in your offline game.
7. Exit your offline game session and now the MH should work online.

If you get an error message saying it could not connect to the server try running d2-mapserver.exe on it's own.
If you are still having problems share your log.txt in the #help channel on discord.

# Setting up from scratch

This maphack has two programs - a map server (d2-mapserver.exe), and the map hack itself (d2r-map-v2.7.4.exe).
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
Note: With d2-map v2.5.8 you no longer need to configure `settings.ini`  
3. Launch D2 Resurrected
4. Run the `d2r-map-v2.x.x.exe` executable
5. Press Ctrl+O in game for options and Ctrl+H for help.

If your mapserver isn't running, then d2r-map should launch it for you.

## Troubleshooting

### Error messages from `d2r-map.exe`

1. When I open `d2-mapserver.exe` a black window shows and quickly disappears.

It means there's a problem with your d2-mapserver, try opening a command prompt and running d2-mapserver that way.  
That will give you a more detailed error message.

2. I get an error message `Public server is down permanently, please remove from settings.ini`

You are still configured to use the old public map server which has been taken down.  
Delete your `settings.ini` file and try again, or at least remove the `baseUrl` setting from the file.

3. I had the error `Could also not find d2-mapserver.exe to launch server`

Your d2r-map.exe is not in the same folder as your d2-mapserver.exe, please follow the setup instructions closer.

4. `Timed out reading map from map server`

Check that your map server is running by visiting <http://localhost:3002/v1/map/12345/2/117/image>   
If you see a map image show up in your browser, then your map server is working.  
If you don't then you need to get `d2-mapserver.exe` working.  
Try re-running `d2-mapserver.exe` and see if any errors are listed in the black window that pops up.  
Run the `serversetup.bat` file again, it will clear any temp files.

### Error messages running `d2-mapserver.exe`

1. Error at startup:  
	If you get the error log below, this is a problem with _*Windows Defender*_.   
	You can fix this by adding the d2-mapserver folder as an exception in Windows Security and then restarting your computer.
	```
	D2-mapserver beta v10 launching...
	Cleaning up cache files...
	Running test: bin/d2-map.exe D:\D2RMH\game --seed 12345 --difficulty 1 --map 1
	Error generating map, here is a raw dump of the logs:
	{"level":30,"time":1647382824018,"source":"map/main.c:91","msg":"Cli:Start","version":"","hash":""}
	{"level":20,"time":1647382824018,"source":"map/main.c:124","msg":"Cli:Arg","game":"D:/D2RMH/game"}
	{"level":20,"time":1647382824018,"source":"map/main.c:105","msg":"Cli:Arg","seed": "0x003039"}
	{"level":20,"time":1647382824018,"source":"map/main.c:109","msg":"Cli:Arg","difficulty":1}
	{"level":20,"time":1647382824018,"source":"map/main.c:113","msg":"Cli:Arg","mapId":1}
	{"level":20,"time":1647382824018,"source":"map/d2_client.c:146","msg":"Init:Dll","path":"D:/D2RMH/game"}
	{"level":30,"time":1647382824018,"source":"map/d2_client.c:161","msg":"Init:Game","version":"","path":"D:/D2RMH/game/"}
	{"level":20,"time":1647382824047,"source":"map/d2_client.c:166","msg":"Init:Offsets:Defined"}
	{"level":20,"time":1647382824049,"source":"map/d2_client.c:127","msg":"Init:Dll:Done","dll":"Fog.dll"}
	{"level":50,"time":1647382824063,"source":"map/d2_client.c:131","msg":"InitFailed","dll":"D2Win.dll"}
	{"level":20,"time":1647382824063,"source":"map/d2_client.c:133","msg":"Init:Dll:Done","dll":"D2Win.dll"}
	{"level":20,"time":1647382824075,"source":"map/d2_client.c:137","msg":"Init:Dll:Done","dll":"D2Lang.dll"}
	```  
2. A slightly different error at startup:  
	If you get the error log below, this is a problem with _*Diablo 2 Lord of Destruction game files*_
        ```
        ERROR: Error generating map data, here is a raw dump of the logs:
        {"level":30,"time":1649110154213,"source":"map/main.c:91","msg":"Cli:Start","version":"","hash":""}
        {"level":20,"time":1649110154213,"source":"map/main.c:124","msg":"Cli:Arg","game":"D://d2-mapserver-v11/game"}
        {"level":20,"time":1649110154213,"source":"map/main.c:105","msg":"Cli:Arg","seed": "0x003039"}
        {"level":20,"time":1649110154213,"source":"map/main.c:109","msg":"Cli:Arg","difficulty":1}
        {"level":20,"time":1649110154213,"source":"map/main.c:113","msg":"Cli:Arg","mapId":1}
        {"level":20,"time":1649110154213,"source":"map/d2_client.c:146","msg":"Init:Dll","path":"D://d2-mapserver-v11/game"}
        {"level":30,"time":1649110154214,"source":"map/d2_client.c:161","msg":"Init:Game","version":"","path":"D://d2-mapserver-v11/game/"}
        {"level":20,"time":1649110154250,"source":"map/d2_client.c:166","msg":"Init:Offsets:Defined"}
        {"level":20,"time":1649110154251,"source":"map/d2_client.c:127","msg":"Init:Dll:Done","dll":"Fog.dll"}
        {"level":50,"time":1649110154270,"source":"map/d2_client.c:131","msg":"InitFailed","dll":"D2Win.dll"}
        {"level":20,"time":1649110154270,"source":"map/d2_client.c:133","msg":"Init:Dll:Done","dll":"D2Win.dll"}
        ```

3. `"Did not find the Diablo 2 LoD files in the expected location"`
    This means you may have extracted the D2 LOD files incorrectly. In the zip file, the folder is called `Diablo II 1.13c` but it should be `game`
4. `"Error: listen EADDRINUSE: address already in use :::3002"`
    This means you have another instance of the map server running, or some other process using that port on your PC.
    Either kills the other instance of the map server, or use a different port with `set PORT=3003`
5. `"Did not find static files in build folder"` or
6. `"Did not find ./bin/d2-map.exe files"`
    This means somehow those files are missing, restore them from the original zip file
7. `"Server error generating map"`
    If you get this in the browser when testing the server, look at the map server window for more information.
    It's likely a problem with your D2 game files.

If you continually have problems with d2-mapserver, then you can try running the server with docker, see this guide: [DOCKERSERVER.md](./DOCKERSERVER.md)  
Docker will run slower and isn't the recommended choice but it is more reliable.