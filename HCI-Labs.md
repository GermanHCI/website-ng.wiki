The HCI Labs page is a compilation of HCI research groups/labs across Germany. All groups are categorised based on universities.

> 📂 Folder Path:
```
_data/labs/
```

All files are named using the university names and are in yml format. 

The format being:
```
university: 
name: 
lab:
  - labname: 
    lablead: 
    link: 
    info:
    logo:
```

1. The name of the university should be added to fields **university** and **name**. 
2. **Lab** field contains list of labs present in that university.
3. **labname** should contain the name of the lab.
4. **lablead** should list out the names of the leads of the lab.
5. **link** field should contain the link to the website or the page where more details of the lab is present.
6. **info** field should contain a short information about the lab.
7. **logo** field is **_optional._** if a logo exists for the lab then, the image must be added to the bellow 📄 file path and the name of this image and its extension should be written in this field.
```
assets/img/labs_logo
```

## Adding new lab
1. First check for the university file, if the file exits then create a new entry in the lab field as explained in the format above. 
2. If the file does not exist then create a new file with the university name in the same folder.
The file name should contain all lowercase letters and instead of whitespaces, "_" should be used. For example:
```
university_of_web.yml
```
Ensure to create fields and data entry based on the above mentioned format.

## Map location
Apart from adding the yml files of new files, the geolocation of the university is required for the map in a js file. It should allow the format,

```
{name: [add uni name here] ,lat: [add latitude here] ,lon: [add longitude here] },
```  

> 📄 File Path:
```
assets/js/map_pins.js
```
Note: Look for the comment in the beginning of the file, it shows where the location should be added.

## Edit lab details
To update information regarding your lab, navigate to your university file in the folder:
```
_data/labs/
```

name necessary changes to the entry data. **Ensure to not change the field names and the -'s.**

With this the labs details can be easily updated and maintained!