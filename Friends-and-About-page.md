The Friends and About pages are simplest markdown documents in this website. They are divided into two parts:

1. Front matter

Front matter is pre-defined content. It should contain the following fields,
* layout: Defines the format of the page
* title: Name of the page and editable field
* header: It is always NO! (should not be edited)
* premalink: Represents the path of the web page.
Example: 

```
---
layout: page-fullwidth
title: "Friends"
header: no
permalink: "/friends"
---
```

2. Content 

* **General Content:** You can add any text, descriptions, or details about the CHI edition. You can refer to previous editions for reference.
* **Headings:** Use `<h2>` HTML tags to format headings. The `class=”head-text”` should be mentioned. Example:
```
<h2 class="head-text"> Organizing Team </h2>
```
* **Lists:** Use a dash (-) followed by a space for bullet points. Example:
```
- Apple
- Banana 
- Orange
```
* **Additional Links: ** to add links to the content, follow the below example in the format
```
[text](link)
```

Example:
```
[special interest group on Human-Computer Interaction](https://fb-mci.gi.de)
```

By following this format, you can easily update and maintain Friends and About pages on the website. 🚀
