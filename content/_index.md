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
        color: black
        image:
          filename: stacked-peaks.svg
          filters:
            brightness: 1.0
          size: cover
          position: center
          parallax: false
  - block: markdown
    content:
      title: "Research"
      text: |
        **Assessing creativity with LLMs.** Human ratings of creative work are slow and expensive. I develop and test ways for language models to score ideas, narratives, and drawings in closer agreement with people.

        **Human–AI collaboration.** I study how people and AI generate and refine ideas together, and how AI can support human thinking rather than replace it.

        **Personalized AI.** I develop language model systems that draw on user profiles, prior experiences, and real-time context, so that the questions they ask and the responses they give fit the individual.

        **Emotion and mental health.** My earlier work used language models to study emotion, personality, substance use, and mental health in interviews and online communities. I now bring that perspective to how people feel and respond when they work with AI.
    design:
      columns: "1"
  - block: markdown
    id: focus
    content:
      title: "2027 Focus"
      text: |
        In 2027 I am pairing my computational background with deeper training in **statistics and research design** and in the **psychology of creativity**, working toward my own experiments on human–AI creativity. [See what I am working on and learning](/post/2027-focus/).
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
      sort_by: Weight
      sort_ascending: true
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
  - block: markdown
    id: mentoring
    content:
      title: "Mentoring & Teaching"
      text: |
        Mentoring is one of the parts of academic life I care about most. I have taught data science, data mining, big data, and capstone courses, and I mentor **high school students** through complete research projects, from a first question to a conference presentation.

        Most recently, a student I mentor presented our work on gaming communities and player sentiment at the **IEEE BigData 2026 High School Symposium**. [Read the story](/post/bigdata-high-school-symposium/) or see [my teaching and mentoring approach](/teaching/).
    design:
      columns: "1"
  - block: markdown
    id: icorps
    content:
      title: "From Research to Practice"
      text: |
        <img src="/uploads/nsf-icorps-national-team.png" alt="NSF I-Corps National Team badge" width="180" style="display:block;margin:0 auto 1.5rem">

        I am an **Entrepreneurial Lead in the NSF I-Corps National Teams Program** (Fall 2026, Cohort #2), following the Fall 2025 Ohio I-Corps cohort. Our team is exploring how AI-driven simulated clients can help trainees practice empathic communication before they meet a real client. We tested the idea in nearly 100 interviews across more than 45 organizations. [Watch our two-minute video and read what I learned](/post/icorps-journey/).
    design:
      columns: "1"
  - block: collection
    id: news
    content:
      title: News & Notes
      count: 5
      filters:
        folders:
          - post
    design:
      view: date-title-summary
      spacing:
        padding: [0, 0, 0, 0]
---
