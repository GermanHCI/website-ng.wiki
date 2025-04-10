The HCI Community pages are in similar format to Friends and About pages. Each markdown file represents a web page.
 
> 📂 Folder Path:

```
pages/community_events/
```

##Exceptions

1. Additional Folders

Files that are linked together in a separate file are grouped together. For example, Virtual-chi 2020 there is a quick access bar that connects to multiple pages whose files are stored together in a new folder under "community_events". 
> 📂 Folder Path:
```
pages/community_events/prechi_20
```

2. HTML code
To customise these pages, one can add html code and css styles in the content part of the document.

3. pre CHI event page

> 📄 File Path:
```
 pages/community_events/pre-chi-event.md
```
The front matter of this file has an additional update. 
### Front matter
```
---
layout: page-fullwidth
title: "German Pre-CHI event - German HCI"
header: no
permalink: "/community/pre-chi-event"
table: All Editions
heading: 
    - Year 
    - Location
    - Organizers
    - Dates
rows:
    - 
        - 2024
        - Saarbrücken
        - Jürgen Steimle, Martin Schmitz, Antonio Krüger, Anna Maria Feit, Paul Strohmeier (Saarland University)
        - April, 25-26, 2024
    -
        - 2023
        - Dresden
        - Raimund Dachselt (Technische Universität Dresden)
        - March 30-31, 2023
    -
        - 2022
        - Ulm
        - Enrico Rukzio (Ulm University)
        - April 6-7, 2022
    -
        - 2020
        - Ulm
        - Enrico Rukzio (Ulm University)
        - April 6-7, 2022
        
    - 
        - 2020
        - Ulm / Günzburg
        - Teresa Hirzle, Enrico Rukzio (Ulm University)
        - Mar 19-20, 2020 (Moved to 2022)
    - 
        - 2019
        - OFFIS Oldenburg
        - Andrii Matviienko, Wilko Heuten, Susanne Boll (OFFIS)
        - April 11-12, 2019

---
```

### Key Fields
Apart from the basic front matter , the following are important fields to form a table,
1.  table: Represents the name of the table.
2.  headings: Represent the column names of this table.
3.  rows: it contains the rows of data regarding pre CHI events.

### Adding new event
Simply add the details of the new event in similar pattern as previous events. Here is a general syntax.

```
rows:
    - 
        - [year]
        - [place]
        - [organizers]
        - [dates]
```

Ensure to add the latest year's event on the top of previous year's events.

