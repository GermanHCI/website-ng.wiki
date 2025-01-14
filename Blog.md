The Blog is a new addition this site. It contains set of articles written by different German HCI researchers.

## General Layout
* Any new page created should have the extension '.md'
* The file name should follow the format 'yyyy-mm-dd-name.md' . It should always be the date of publication followed by any name the author wishes to provide. If the name is two or more words '-' should be used instead of a space ' '.
* The contents should always start with front matter on top then followed by the article body of the blog. 
For example:
File name : 2025-01-14-sample-template.md
Content:\
```
---
layout: page
title: "Sample Blog"
---
This is a sample blog
```

## Front matter
Front Matter is ver important in Blog pages. It provides various options of adding content in different formats. Apart from the general front matters like layout, Title and so on. There are certain options specific to these blog pages. 

### layout
there are three options in Layout 
* Page 
* Page-fullwidth 
* Video

### subheadline
It is an additional sub-headline used along side the title. \
Syntax: \
```
subheadline: "dummy headline content goes here"
```

### teaser
Teaser is a small preview of the blog content that is visible in the home page and/or in the archive.\
Syntax:\
```
teaser: "Preview content goes here"
```

### tags
Tags are like social media hashtags. They tell the reader about the content in simple one word tags. They do have have any linked functionality. \
Syntax: \
```
tags:
    - HCI
    - CHI'24 
```