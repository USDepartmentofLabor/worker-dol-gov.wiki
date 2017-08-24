Here's the annotated front matter data for an action page:

```yaml
# Page title
title: EEOC Complaint

# Layout template (always "action")
layout: action

# Heading at the top of the page
header: Filing a complaint with the OFFCP or EEOC

# Steps in the process
# Each step has 'text' and 'img' 
# Some steps have 'subpoints' for generating a nested list
steps:
  - text: "Gather information to file your complaint:"
    subpoints:
      - Your name, address, and telephone number
      - The name, address, and telephone number of the employer (or employment agency or union) you want to file a complaint against
      - The number of employees employed there (if known)
      - A short description of the events you believe were discriminatory (for example, you were fired, demoted, harassed)
      - When the events took place
      - Why you believe you were discriminated against (such as your race, color, religion, sex, pregnancy, gender identity, and sexual orientation, national origin, age (40 or older), disability, genetic information, or veteran status)
    img: "/assets/img/icons/steps/PenAndPaper_Icon.png"
  - text: "Decide how you want to file:"
    subpoints:
      - By mail
      - "In person at a regional [EEOC](https://www.eeoc.gov/field/index.cfm) or [OFCCP](https://www.dol.gov/ofccp/contacts/regkeyp.htm) office"
      - By phone with the EEOC
      - By fax with OFCCP
    img: "/assets/img/icons/steps/Website_Icon.png"
  - text: After you file your complaint, we’ll give you a copy of it with a complaint number. We’ll review your complaint and contact you if we need more information.
    img: "/assets/img/icons/steps/LegalForm_Icon.png"
  - text: We will work with you to answer your questions and determine whether an investigation is the best course of action.
    img: "/assets/img/icons/steps/SpeechBubble_Icon.png"
  - text: If we determine the law may have been violated, we’ll try to reach a voluntary settlement with the employer. If we find sufficient evidence during the investigation, you may be entitled to monetary relief or other remedies.
    img: "/assets/img/icons/steps/Gavel_Icon.png"

# The sidebar on an action page
here-to-help:
  - All services are free and confidential. We will not disclose any information to your employer unless you decide to file a formal complaint.
  - Please note that it is illegal for your employer to fire, demote, harass, or otherwise retaliate against you for filing a complaint with the OFCCP or EEOC.

# One or more links with labels for filing a claim
actions:
- url: https://www.dol.gov/ofccp/regs/compliance/pdf/pdfstart.htm
  label: File with OFCCP
- url: https://www.eeoc.gov/employees/howtofile.cfm
  label: File with EEOC

# Only the combined EEOC-OFCCP page has a disclaimer below the action buttons
disclaimer: "Note: OFCCP and EEOC work together to investigate discrimination, and each agency can accept discrimination complaints on behalf of the other agency. The agency you file a complaint with will determine whether it should handle the complaint, or refer it to the other agency and inform you of the referral."
```

And here's a visual guide:
![action page](https://user-images.githubusercontent.com/1696495/29688235-e23965c0-88d3-11e7-8565-9a6a8ac52225.png)
