---
title: ''
summary: ''
type: landing

sections:
  - block: hero
    content:
      title: Exploring Insect Ecology, Physiology and Behaviour
      text: Researching biodiversity along environmental gradients and studying insect responses to extreme events.
      eyebrow: Entomology Lab · Southern Cross University
      primary_action:
        text: Our research
        url: /projects/
      secondary_action:
        text: Lab members
        url: /people/
  - block: markdown
    content:
      title: Entomology Lab @ SCU
      subtitle: Southern Cross University, Northern Rivers, NSW, Australia
      text: |-
        At the Entomology Lab at SCU, our research examines the interconnected topics of biological and geographical diversity of insects. We investigate how climate change affects insect ecology, behaviour and physiology.
    design:
      columns: '1'
  - block: collection
    id: research
    content:
      title: Current Research
      filters:
        folders:
          - projects
      sort_by: weight
      sort_ascending: true
    design:
      view: article-grid
      fill_image: false
      columns: 3
      show_date: false
      show_read_time: false
      show_read_more: true
  - block: collection
    id: news
    content:
      title: Latest News
      subtitle: ''
      text: ''
      page_type: blog
      count: 3
      filters:
        author: ''
        category: ''
        tag: ''
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ''
      offset: 0
      order: desc
    design:
      view: card
      spacing:
        padding: [0, 0, 0, 0]
  - block: markdown
    id: publications
    content:
      title: Publications and outputs
      text: |-
        - [Google Scholar](https://scholar.google.com.au/citations?user=oLlsq5YAAAAJ&hl=en)
        - [ORCID](https://orcid.org/0000-0002-2850-2307)
        - [ResearchGate](https://www.researchgate.net/profile/Nigel-Andrew)
    design:
      columns: '1'
  - block: contact-info
    id: contact
    content:
      title: Contact Us
      subtitle: Entomology Lab, Southern Cross University
      address:
        lines:
          - Entomology Lab
          - Southern Cross University
          - Northern Rivers, NSW, Australia
      social:
        - icon: academicons/orcid
          url: https://orcid.org/0000-0002-2850-2307
        - icon: academicons/google-scholar
          url: https://scholar.google.com.au/citations?user=oLlsq5YAAAAJ&hl=en
        - icon: academicons/researchgate
          url: https://www.researchgate.net/profile/Nigel-Andrew
      show_form: true
      form_action: https://formspree.io/f/xaejkogy
---
