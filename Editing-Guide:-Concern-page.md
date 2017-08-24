Concern pages have the following front matter data:

```yaml
# The title of the page
title: Age

# The layout template to use, always concern-details
layout: concern-details

# The concern category, i.e. which accordion item, it falls under
# Can be one or more items
concern:
 - I was treated unfairly
 - I was fired or not hired

# The right that this applies to. Can be one more more items
right: equality-rights

# The sentence that describes the concern. This is what is displayed in the accordion and on rights pages
summary: "I was treated unfairly because of my age"

# Optional: The order that the concern should be listed in, both in the accordion and on the rights page
# If empty, they'll just be sorted alphabetically
order: 1

# The name of the "blurb" partial to include at the top of the concern page
blurb: equality

# The action page or pages to link to
actions:
  - action: eeoc-claim
    label: Learn more

# The related links to include in the sidebar
related_links:
  - title: "Age Discrimination"
    url: https://www.eeoc.gov/laws/types/age.cfm
  - title: "Facts About Age Discrimination"
    url: https://www.eeoc.gov/eeoc/publications/age.cfm
  - title: "Age Discrimination"
    url: https://www.dol.gov/general/topic/discrimination/agedisc

# The name of the "contactinfo" blurb to include
contact:
  - contact-eeoc
```

Here's a visual guide:

![concern](https://user-images.githubusercontent.com/1696495/29688238-e240d47c-88d3-11e7-9109-29086470b846.png)
