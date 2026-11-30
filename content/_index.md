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


  - block: markdown
    content:
      title: ''
      text: |-
        <div class="mb-16">
          <div class="flex items-center gap-4 mb-8">
            <div class="flex-shrink-0 w-12 h-12 bg-primary-100 dark:bg-primary-900/50 rounded-full flex items-center justify-center">
              <svg class='w-6 h-6 text-primary-600 dark:text-primary-400' xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M20.25 14.15v4.5a2.25 2.25 0 0 1-2.25 2.25h-15a2.25 2.25 0 0 1-2.25-2.25v-4.5m19.5-9a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0v.243a2.25 2.25 0 0 1-.659 1.591l-5.432 5.432a2.25 2.25 0 0 0-.659 1.591v2.927a2.25 2.25 0 0 1-1.244 2.007l-9.694 5.23a1.5 1.5 0 0 1-2.112-1.391V6.75c0-1.036.84-1.875 1.875-1.875h15.796c1.035 0 1.875.84 1.875 1.875z"/></svg>
            </div>
            <h3 class="text-xl sm:text-2xl lg:text-3xl font-bold text-gray-900 dark:text-white tracking-tight">Experience</h3>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div class="group h-full flex flex-col bg-gradient-to-br from-white/90 to-primary-50/30 dark:from-gray-800/90 dark:to-primary-900/20 rounded-xl p-6 shadow-md hover:shadow-xl transition-all duration-300 border border-transparent hover:border-primary-200 dark:hover:border-primary-800 backdrop-blur-md">
              <div class="flex gap-4">
                <div class="flex-shrink-0 w-12 h-12 bg-primary-600 rounded-full flex items-center justify-center shadow-md">
                  <svg class='w-6 h-6 text-white' xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M20.25 14.15v4.5a2.25 2.25 0 0 1-2.25 2.25h-15a2.25 2.25 0 0 1-2.25-2.25v-4.5m19.5-9a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0v.243a2.25 2.25 0 0 1-.659 1.591l-5.432 5.432a2.25 2.25 0 0 0-.659 1.591v2.927a2.25 2.25 0 0 1-1.244 2.007l-9.694 5.23a1.5 1.5 0 0 1-2.112-1.391V6.75c0-1.036.84-1.875 1.875-1.875h15.796c1.035 0 1.875.84 1.875 1.875z"/></svg>
                </div>
                <div class="flex-1 flex-grow">
                  <p class="text-lg font-bold text-gray-900 dark:text-white group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors">Research Assistant</p>
                  <p class="text-sm text-gray-600 dark:text-gray-400 font-medium mt-1">Stanford University, Bøttcher Group</p>
                  <p class="text-xs text-gray-500 dark:text-gray-500 mt-2">Oct 2025 – Present</p>
                </div>
              </div>
            </div>
            <div class="group h-full flex flex-col bg-gradient-to-br from-white/90 to-primary-50/30 dark:from-gray-800/90 dark:to-primary-900/20 rounded-xl p-6 shadow-md hover:shadow-xl transition-all duration-300 border border-transparent hover:border-primary-200 dark:hover:border-primary-800 backdrop-blur-md">
              <div class="flex gap-4">
                <div class="flex-shrink-0 w-12 h-12 bg-primary-600 rounded-full flex items-center justify-center shadow-md">
                  <svg class='w-6 h-6 text-white' xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M20.25 14.15v4.5a2.25 2.25 0 0 1-2.25 2.25h-15a2.25 2.25 0 0 1-2.25-2.25v-4.5m19.5-9a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0v.243a2.25 2.25 0 0 1-.659 1.591l-5.432 5.432a2.25 2.25 0 0 0-.659 1.591v2.927a2.25 2.25 0 0 1-1.244 2.007l-9.694 5.23a1.5 1.5 0 0 1-2.112-1.391V6.75c0-1.036.84-1.875 1.875-1.875h15.796c1.035 0 1.875.84 1.875 1.875z"/></svg>
                </div>
                <div class="flex-1 flex-grow">
                  <p class="text-lg font-bold text-gray-900 dark:text-white group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors">AI Safety Research Fellow</p>
                  <p class="text-sm text-gray-600 dark:text-gray-400 font-medium mt-1">Supervised Program for Alignment Research (SPAR)</p>
                  <p class="text-xs text-gray-500 dark:text-gray-500 mt-2">Sept 2026 – Present</p>
                </div>
              </div>
            </div>
            <div class="group h-full flex flex-col bg-gradient-to-br from-white/90 to-primary-50/30 dark:from-gray-800/90 dark:to-primary-900/20 rounded-xl p-6 shadow-md hover:shadow-xl transition-all duration-300 border border-transparent hover:border-primary-200 dark:hover:border-primary-800 backdrop-blur-md">
              <div class="flex gap-4">
                <div class="flex-shrink-0 w-12 h-12 bg-primary-600 rounded-full flex items-center justify-center shadow-md">
                  <svg class='w-6 h-6 text-white' xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M20.25 14.15v4.5a2.25 2.25 0 0 1-2.25 2.25h-15a2.25 2.25 0 0 1-2.25-2.25v-4.5m19.5-9a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0v.243a2.25 2.25 0 0 1-.659 1.591l-5.432 5.432a2.25 2.25 0 0 0-.659 1.591v2.927a2.25 2.25 0 0 1-1.244 2.007l-9.694 5.23a1.5 1.5 0 0 1-2.112-1.391V6.75c0-1.036.84-1.875 1.875-1.875h15.796c1.035 0 1.875.84 1.875 1.875z"/></svg>
                </div>
                <div class="flex-1 flex-grow">
                  <p class="text-lg font-bold text-gray-900 dark:text-white group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors">Security Engineering Intern</p>
                  <p class="text-sm text-gray-600 dark:text-gray-400 font-medium mt-1">Rivian & Volkswagen Group</p>
                  <p class="text-xs text-gray-500 dark:text-gray-500 mt-2">June 2026 – Sept 2026</p>
                </div>
              </div>
            </div>
            <div class="group h-full flex flex-col bg-gradient-to-br from-white/90 to-primary-50/30 dark:from-gray-800/90 dark:to-primary-900/20 rounded-xl p-6 shadow-md hover:shadow-xl transition-all duration-300 border border-transparent hover:border-primary-200 dark:hover:border-primary-800 backdrop-blur-md">
              <div class="flex gap-4">
                <div class="flex-shrink-0 w-12 h-12 bg-primary-600 rounded-full flex items-center justify-center shadow-md">
                  <svg class='w-6 h-6 text-white' xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M20.25 14.15v4.5a2.25 2.25 0 0 1-2.25 2.25h-15a2.25 2.25 0 0 1-2.25-2.25v-4.5m19.5-9a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0v.243a2.25 2.25 0 0 1-.659 1.591l-5.432 5.432a2.25 2.25 0 0 0-.659 1.591v2.927a2.25 2.25 0 0 1-1.244 2.007l-9.694 5.23a1.5 1.5 0 0 1-2.112-1.391V6.75c0-1.036.84-1.875 1.875-1.875h15.796c1.035 0 1.875.84 1.875 1.875z"/></svg>
                </div>
                <div class="flex-1 flex-grow">
                  <p class="text-lg font-bold text-gray-900 dark:text-white group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors">Threat Intelligence Intern</p>
                  <p class="text-sm text-gray-600 dark:text-gray-400 font-medium mt-1">The Cyber Security Forum Initiative</p>
                  <p class="text-xs text-gray-500 dark:text-gray-500 mt-2">Sept 2025 – Present</p>
                </div>
              </div>
            </div>
            <div class="group h-full flex flex-col bg-gradient-to-br from-white/90 to-primary-50/30 dark:from-gray-800/90 dark:to-primary-900/20 rounded-xl p-6 shadow-md hover:shadow-xl transition-all duration-300 border border-transparent hover:border-primary-200 dark:hover:border-primary-800 backdrop-blur-md">
              <div class="flex gap-4">
                <div class="flex-shrink-0 w-12 h-12 bg-primary-600 rounded-full flex items-center justify-center shadow-md">
                  <svg class='w-6 h-6 text-white' xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M20.25 14.15v4.5a2.25 2.25 0 0 1-2.25 2.25h-15a2.25 2.25 0 0 1-2.25-2.25v-4.5m19.5-9a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0v.243a2.25 2.25 0 0 1-.659 1.591l-5.432 5.432a2.25 2.25 0 0 0-.659 1.591v2.927a2.25 2.25 0 0 1-1.244 2.007l-9.694 5.23a1.5 1.5 0 0 1-2.112-1.391V6.75c0-1.036.84-1.875 1.875-1.875h15.796c1.035 0 1.875.84 1.875 1.875z"/></svg>
                </div>
                <div class="flex-1 flex-grow">
                  <p class="text-lg font-bold text-gray-900 dark:text-white group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors">Research Assistant</p>
                  <p class="text-sm text-gray-600 dark:text-gray-400 font-medium mt-1">Georgia Tech Cyber Forensics Lab</p>
                  <p class="text-xs text-gray-500 dark:text-gray-500 mt-2">Aug 2023 – Aug 2025</p>
                </div>
              </div>
            </div>
            <div class="group h-full flex flex-col bg-gradient-to-br from-white/90 to-primary-50/30 dark:from-gray-800/90 dark:to-primary-900/20 rounded-xl p-6 shadow-md hover:shadow-xl transition-all duration-300 border border-transparent hover:border-primary-200 dark:hover:border-primary-800 backdrop-blur-md">
              <div class="flex gap-4">
                <div class="flex-shrink-0 w-12 h-12 bg-primary-600 rounded-full flex items-center justify-center shadow-md">
                  <svg class='w-6 h-6 text-white' xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M20.25 14.15v4.5a2.25 2.25 0 0 1-2.25 2.25h-15a2.25 2.25 0 0 1-2.25-2.25v-4.5m19.5-9a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0a3 3 0 0 0-3-3H5.25a3 3 0 0 0-3 3m19.5 0v.243a2.25 2.25 0 0 1-.659 1.591l-5.432 5.432a2.25 2.25 0 0 0-.659 1.591v2.927a2.25 2.25 0 0 1-1.244 2.007l-9.694 5.23a1.5 1.5 0 0 1-2.112-1.391V6.75c0-1.036.84-1.875 1.875-1.875h15.796c1.035 0 1.875.84 1.875 1.875z"/></svg>
                </div>
                <div class="flex-1 flex-grow">
                  <p class="text-lg font-bold text-gray-900 dark:text-white group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors">AI Software Engineering Intern</p>
                  <p class="text-sm text-gray-600 dark:text-gray-400 font-medium mt-1">Leverage Global Consulting</p>
                  <p class="text-xs text-gray-500 dark:text-gray-500 mt-2">May 2023 – Aug 2024</p>
                </div>
              </div>
            </div>
          </div>
        </div>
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
