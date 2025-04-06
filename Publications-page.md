All publications are compiled in a single BibTeX file, formatted for citation and display on the website.

📄 File Path: _bibliography/references.bib

# Adding a New Paper

1. **Use the BibTeX format** when adding a new publication.
2. **Include a _tags_ field** to categorize the paper.
Example Entry


🔹 Important Notes:
* Always **add new papers at the top** of the file.
* The **tags** field is used for filtering and searching publications on the website.

# Updating the Website
Once all papers have been added, follow these steps to update the site:

1. **Copy and Delete the BibTeX file locally**
  * Navigate to: 📄 _data/_references_yaml/references.yaml
  * Copy this file to the _data/ folder.
  * Delete the old _data/_references_yaml/references.yaml file.

2. **Run the following command in the project directory:**
` Jekyll serve `

3. **Push the updated code to GitHub.**

✅ **Publication tags ** (displayed in the search bar) are updated automatically—no manual updates required!
