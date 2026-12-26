---
title: ""
date: 2026-12-26
type: landing
design:
  spacing: "5rem"
sections:
  - block: resume-biography-3
    content:
      username: admin
      text: ""
      button:
        text: Download CV
        url: uploads/resume.pdf
    design:
      css_class: dark
      background:
        color: "#17243a"
  - block: markdown
    content:
      title: "Research"
      text: |
        My research sits at the intersection of **computational psychology, artificial intelligence, and human-AI interaction**. I use natural language processing and large language models to study psychological characteristics and behavior, develop computational approaches to assessment, and investigate how AI can support human creativity.

        My current work at Penn State focuses on personalized LLMs, AI creativity, and LLM-based creativity assessment. My broader research portfolio includes personality inference from interviews, mental health and substance-use discourse, personalized AI, and digital human modeling.
    design:
      columns: "1"
  - block: collection
    id: papers
    content:
      title: Selected Publications
      filters:
        folders:
          - publication
        featured_only: true
      count: 0
      archive:
        enable: true
        text: See all publications
        link: publication/
    design:
      view: citation
  - block: collection
    id: talks
    content:
      title: Talks & Presentations
      filters:
        folders:
          - event
    design:
      view: article-grid
      columns: 1
  - block: markdown
    content:
      title: "Invited Workshops"
      text: |
        - **AI-Driven Tools to Understand, Estimate, and Model the Impacts of Psychopathology**. Presenter, Society for Research in Psychopathology (SRP) Annual Meeting, Los Angeles, CA. *September 2025*
        - **AI for Mental Health Boot Camp**, Duke University. Competitively selected (37 of 100+ applicants). *May 2025*
    design:
      columns: "1"
---
