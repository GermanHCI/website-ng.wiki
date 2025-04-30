# Blog

The website supports two types of blog post layouts:
- **Page layout** – for regular articles and written content  
- **Video layout** – for posts focused on video content


## 📝 Page Layout

This is used for standard blog posts that may include text, images, and formatting.

### 📄 Frontmatter Fields (Required)
These must be included at the top of your markdown file:

```yaml
layout: page
title: "Your Blog Title"
subheadline: "A brief summary or tagline"
teaser: "Short teaser text shown on the blog overview"
```

### 🔖 Optional Fields

- **`tags`**:  
  Adds descriptive tags at the bottom of the blog post. These help categorize and filter posts.

- **`contentfile`**:  
  This field is **required only if you're including images** in your post.  
  - The value should be the **name of the image file** (or file that includes images).  
  - The file must be placed inside the `assets/img/blog/` folder.  
  - This feature allows the blog to load and display images correctly.

📌 **Note:**  
The `contentfile` is a custom addition and **must be included** if your blog post contains images.

📌 For full frontmatter options and examples, refer to:
```
_drafts/page_all_frontmatter.md
```

# 🎬 Video Layout

This layout is used for embedding video content in a simple and clean format.

## 📄 Reference Template:
- Check the sample file: 
```
_drafts/video.md
```
- Use this as a base when creating your own video blog post.

## 🗂️ Creating a New Blog Post

Follow these steps to add a new blog post:

1. **File Naming Format**  
   Name your blog post file using the following format:  
```
yyyy-mm-dd-your-post-name.md
```
**Example:**  
```
2025-04-30-new-interaction-designs.md
```

2. **Add the Frontmatter**  
Include the required frontmatter fields depending on the layout you are using (`page` or `video`).

3. **Write Your Content**  
Add your article or description below the frontmatter section.

4. **Add Images (if needed)**  
- If your post includes images, set the `contentfile` field in the frontmatter.  
- Make sure the referenced file is placed in the `assets/img/blog/` directory.


💡 Example blogs and inspiration:
[Feeling Responsive Blog Examples](https://phlow.github.io/feeling-responsive/blog/)
