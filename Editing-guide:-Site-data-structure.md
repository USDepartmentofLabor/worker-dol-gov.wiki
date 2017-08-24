There are three primary types of pages to know about: concerns pages (e.g. "I was treated unfairly because of my age"), rights pages (e.g. "Equality rights") and action pages (e.g. "DOJ Complaint"). The three types of pages live in their respective folders: `_concerns`, `_rights`, and `_actions`. 

![worker flow](https://user-images.githubusercontent.com/1696495/29689061-b20b3aba-88d6-11e7-91c1-05acc89b8be6.png)

Each page type uses [YAML front matter](http://jekyllrb.com/docs/frontmatter/) for defining various properties. In addition to the front matter, pages have a content area. Depending on the layout template used, the page content will be output in different places on the page.

In addition to the unique page types, there's modular content. Each one is just a simple markdown file with no necessary YAML front matter:

- **Sidebars** (`/_sidebars/`): These include elaws sidebar content and the career info block. 
- **Blurbs** (`/_blurbs/`): These are the short paragraphs that appear at the top of concern pages. 
- **Contact info** (`/_contactinfo/`): These are the blocks about where to call with questions that appear at the bottom of concern pages. 