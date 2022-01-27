

## Understanding YAML

The item filter is defined as YAML, which is a standard and common file type mostly used for configuration.  
If you want to understand the basic concepts of YAML you'll find all sorts of content on Google.  

But the best way to describe it is a tree like syntax, using spaces/tabs to define which level each line is on.  
So in the below example, `AlertName1` is a child of `Alerts`, and `quality` is a child of `AlertName1`.  
```
Alerts:
    AlertName1:
       quality:
          - Normal
          - Rare
    AlertName2:
       ...
```
A hyphen means it's an entry in a list, like a bullet point.  
In the above example, `quality` has a child list of 2 items - `Normal` and `Rare`.  
A list can be 1 or more in length, each item being on their own list.  


## Basic structure
When defining the filter filter, everything is grouped into 'alerts', each 'alert' is looking for a different item or group of items.  
An alert can have it's own color and sound effect. So you would have 1 alert for runes, 1 alert for charms and so on but you can set a different sound effect for each alert.

`itemfilter.yaml` is broken up into 2 sections, the `enabledAlerts` and the defined alerts.

In the defined alerts section under `Alerts:` you can name and configure any item alert you please.
Each alert can have it's own color in how it shows on the map, plus a unique sound effect (optional).


## Defining an alert

The default `itemfilter.yaml` comes with 8 or so alerts already configured. You can easily add additional alerts to this list.
You just need to add a new child under `Alerts:` with any free text alert name.

For example, you could add this text at the bottom of the yaml file, which would define a new alert called 'RareStuff'
```
    RareStuff:
	quality:
		- Rare
	items:
		- Ring
		- Amulet
		- Diadem
		- Tiara
		- Coronet
		- Circlet
	color: FFFF00
	speak: false
```
You can then add 'RareStuff' to the list of 'enabledAlerts' at the top of the file.


1. `<AlertName>:`  This can be whatever you want to label your alert, cannot contain spaces and must not be a duplicate.  

2. `quality:` will let you specify which qualities to include. If you leave this section out then all qualities will be matched. Valid qualities include:  
```
- Inferior  
- Normal  
- Magic  
- Rare  
- Unique  
- Set  
```

3. `items`: here you can list which items to match. (refer to the list below)  
Each item needs to be on it's own line starting with a `-`  
If you want an item with a certain number of sockets, simply add a comma and the number of sockets e.g. `- Mage Plate, 3`  
If you want to match multiple socket amounts for a single item simply define the item twice e.g. `- Monarch, 3` `- Monarch, 4`  

4. `color`: the color of the alert as it appears on the map
5. `soundeffect`: the filename of a sound effect that you may want to include (optional)
6. `speak`: true/false, if you leave this out then true is assumed. But you can set to false if you want to suppress text to speech for that alert.



