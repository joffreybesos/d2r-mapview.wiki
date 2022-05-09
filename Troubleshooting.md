## Troubleshooting

### Error messages from `d2r-map.exe`

1. When I open `d2-mapserver.exe` a black window shows and quickly disappears.

Try following this guide instead <https://github.com/joffreybesos/d2r-mapview/wiki/Run-map-server-from-source-code>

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