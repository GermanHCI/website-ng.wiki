The website compiles information about past CHI editions on the Editions page. Each CHI edition has its own dedicated page with complete details.


## The Editions Page

> 📄 File Path: 
```
pages/germanhci@chi.md
```
The front matter (the section at the top) should not be edited. It contains essential settings for displaying the page correctly.
The content below the front matter can be updated to include new CHI editions.


### How to Add a New CHI Edition

To add a new CHI edition, follow this format:

```
 - [YEAR – German HCI @ CHI in LOCATION](editions/YEAR)
```

Where,
* ‘-’ represents the content in a list option
* [name] * - contains the name that should be visible. The name is in the format YEAR – German HCI @ CHI in LOCATION
* (path) - connects the name to this path. It's in the format editions/YEAR and represents the location of the file.

Example:
```
- [2024 – German HCI @ CHI in Honolulu, Hawaiʻi, USA](editions/2024)
```



## Each Edition’s Page

> 📂 Folder Path:
```
 pages/editions/
```

This folder contains separate markdown files for each CHI edition.

### How to Add a New Edition

1. Create a new markdown file with the year as its name (e.g., 2025.md).
2. Add the front matter at the top of the file using the following format:

```
---
layout: page-fullwidth
title: "YEAR – German HCI @ CHI in LOCATION"
header: no
permalink: "/editions/YEAR"
image: CHIXXXX.png  # Optional
---
```


### ✅ Editable Fields:

* **title:** Update with the correct year and location.
* **permalink:** Set the correct year in the URL.
* **image:** (Optional) If there's a poster, upload it to assets/img/chi_posters/ and mention its filename here. If no image is available, this field can be omitted.


### Adding Content

* **General Content:** You can add any text, descriptions, or details about the CHI edition. You can refer to previous editions for reference.

* **Headings:** Use `<h2>` HTML tags to format headings. The `class=”head-text”` should be mentioned. Example:

```
<h2 class="head-text"> Organizing Team </h2>
```

* **Lists:** Use a dash (-) followed by a space for bullet points. Example:

```
- Apple
- Mango
- Orange
```



By following this format, you can easily update and maintain CHI edition pages on the website! 🚀