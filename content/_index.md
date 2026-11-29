---
# Leave the homepage title empty to use the site title
title: ''
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: '6rem'

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/Ananya_Tadepalli_Resume.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      # Apply a gradient background
      css_class: hbx-bg-gradient
      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded

      # ⬇️ NEW: Experience block goes right here, directly after the biography block
  - block: markdown
    content:
      title: 'Experience'
      subtitle: ''
      text: |-
        **AI Safety Research Fellow**, Supervised Program for Alignment Research (SPAR) | Sept 2026 – Present

        **Cybersecurity Management System Security Engineering Intern**, Rivian and Volkswagen Group Technologies | June 2026 – Sept 2026

        **Research Assistant**, Stanford University, Bøttcher Group (Applied Physics) | Oct 2025 – Present

        **Research Assistant**, Georgia Tech Cyber Forensics & Innovation Laboratory | Aug 2023 – Aug 2025

        **AI Software Engineering Intern**, Leverage Global Consulting | May 2023 – Aug 2024

        [See full experience →](experience/)
    design:
      columns: '1'
  - block: markdown
    content:
      title: 'My Research Interests'
      subtitle: ''
      text: |-
        I'm currently focused on quantum computing, characterizing superconducting quantum devices at Stanford with cryogenic RF measurements and custom low-noise electronics. I'm also working in AI safety and cybersecurity, researching how to defend large language models against malicious fine-tuning and tampering.

        Please reach out at ananyat [at] stanford.edu to collaborate!
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Featured Publications
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: article-grid
      columns: 2
  # - block: collection
  #   content:
  #     title: Recent Publications
  #     text: ''
  #     filters:
  #       folders:
  #         - publications
  #       exclude_featured: false
  #   design:
  #     view: citation
  - block: collection
    id: talks
    content:
      title: Recent Talks
      filters:
        folders:
          - events
    design:
      view: article-grid
      columns: 2
  - block: collection
    id: certifications
    content:
      title: "Relevant Certifications"
      filters:
        folders:
          - certifications
    design:
      view: article-grid
      columns: 3
  - block: collection
    id: projects
    content:
      title: "Relevant Projects"
      filters:
        folders:
          - projects
    design:
      view: article-grid
      columns: 3
  - block: collection
    content:
      title: Relevant Courses
      text: ''
      filters:
        folders:
          - courses
        exclude_featured: false
      count: 0
    design:
      view: citation
  - block: collection
    id: news
    content:
      title: Recent Blogs
      subtitle: ''
      text: ''
      # Page type to display. E.g. post, talk, publication...
      page_type: blog
      # Choose how many pages you would like to display (0 = all pages)
      count: 5
      # Filter on criteria
      filters:
        author: ''
        category: ''
        tag: ''
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ''
      # Choose how many pages you would like to offset by
      offset: 0
      # Page order: descending (desc) or ascending (asc) date.
      order: desc
    design:
      view: article-grid
      columns: 3
      # Reduce spacing
      spacing:
        padding: [0, 0, 0, 0]

---
