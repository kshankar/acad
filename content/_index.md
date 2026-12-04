---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: collection
    id: papers
    content:
      title: Recent Publications
      filters:
        folders:
          - publications
      count: 6
      order: desc
    design:
      view: article-grid
      columns: 3
  - block: collection
    id: grants
    content:
      title: Grants & Funded Projects
      text: Selected research grants and industry-funded projects as Principal Investigator, Project Leader, or Co-Researcher.
      filters:
        folders:
          - projects
      count: 6
      order: desc
    design:
      view: article-grid
      fill_image: false
      columns: 3
      show_date: false
      show_read_time: false
      show_read_more: false
  - block: resume-awards
    id: accomplishments
    content:
      title: Accomplishments
      username: me
  - block: markdown
    id: ip
    content:
      title: Intellectual Property
      subtitle: ''
      text: |-
        Copyright works notified to the Copyright Controller of Malaysia (MyIPO) under the Copyright Act 1987, owned by Universiti Sains Malaysia.

        - **2026** — *A Lightweight DNS-Based Cybersecurity Framework for SMEs* (FalconSight)
        - **2025** — *Cybersecurity Training and Capacity Building Framework*
        - **2025** — *Vulnerability Assessment and Penetration Testing Framework*
        - **2025** — *Cyber Deception Device for Legacy Hardware*
        - **2025** — *Malaysian SMEs Cybersecurity Readiness Survey*
        - **2023** — OwlSight

        Further patent and utility-innovation protection arising from the continuing development of OwlSight is being pursued.
    design:
      columns: '1'
  # NOTE: the "Upcoming Talks & Events" collection (folder: events) was removed on
  # 2026-12-04 because GISEC and SOBA are now past. When a new future event is added
  # under content/events/, restore a `collection` block with id: events here.
  - block: collection
    id: news
    content:
      title: Recent News
      subtitle: ''
      text: ''
      # Page type to display. E.g. post, talk, publication...
      page_type: blog
      # Choose how many pages you would like to display (0 = all pages)
      count: 10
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
      # Choose a layout view
      view: card
      # Reduce spacing
      spacing:
        padding: [0, 0, 0, 0]
  - block: markdown
    id: talks
    content:
      title: Talks & Invited Presentations
      subtitle: ''
      text: |-
        Selected international invited talks and keynotes. *(See [Services](/experience/#services) for a fuller list of professional service and committee roles, or [Accomplishments](#accomplishments) for awards and recognitions.)*

        - **2026** — Trainer, [Hands-on Cybersecurity Awareness Workshop for PDC Telco](/events/pdc-telco-awareness-workshop-2026/), BitRanger (3 December)
        - **2026** — Webinar speaker, "The Click Was Inevitable, The Breach Wasn't. Secure Your Business!", BitRanger (online, 5 November)
        - **2026** — Trainer, [Cybersecurity Awareness Workshop for Penang State Agencies](/events/digital-penang-awareness-workshop-2026/), Digital Penang (12 October)
        - **2026** — Panel Moderator, "Cybersecurity & Data Protection for Business Growth", SOBA 2026 Connect Penang, Star Media Group, Batu Kawan, Penang
        - **2026** — "Tracking the Unseen: Monitoring and Investigating P2P Botnets" (GISEC Academy workshop) and "Think Before You Trust" (XLABS), [GISEC Global 2026](https://gisec.ae/agenda), Dubai Exhibition Centre, UAE
        - **2026** — Keynote, "Cybersecurity in the Boardroom: What Every CEO Must Know Before the Next Attack", BitRanger x USM CYRES executive webinar (online, 1 September)
        - **2026** — "ISIF Asia OpenSOC SEA-NREN initiative: Empowering research networks against cyber threats", APAN62 Security Working Group, Auckland, New Zealand
        - **2026** — "Case Study: OwlSight as a Tool for Security Operations", Cybersecurity and AI for Smart Industry Symposium 2026, Penang Skills Development Centre (PSDC)
        - **2026** — "Fikir Dahulu Sebelum Klik" (Think Before You Click), Program MADANI Kita @ PIHEX 2026: NADI x Cybersecurity (MCMC), Politeknik Seberang Perai
        - **2026** — Keynote, "AI, Quantum and Emerging Technologies: Preparing for the Next Cybersecurity Paradigm", Phoenix Summit 2026, Dhaka, Bangladesh
        - **2026** — OpenSOC SEA-NREN initiative, APAN61 and its Security Working Group (as co-chair), Dhaka, Bangladesh
        - **2025** — Trainer, [Cybersecurity Awareness Workshop 2025](/events/digital-penang-awareness-workshop-2025/), Digital Penang (26 May)
        - **2025** — Panellist, Human Factor in Cybersecurity, Penang Digital Economy Summit (PDES) 2025
        - **2025** — Panellist, Anti Scam Forum: Think Before You Act, IPD Barat Daya, Queensbay Mall, Penang
        - **2025** — "Cybersecurity Concerns for Energy Domain", ERIA/ERAB Cyber and Physical System Security Workshop, Kuala Lumpur
        - **2024** — "Cybersecurity Best Practices in Academic Environment", Universitas Brawijaya (Launch of UB-CSIRT)
        - **2024** — "Building Cyber Resilience through Defending against Social Engineering Attacks", IEEE Computational Intelligence Society / Universitas Nusa Putra
        - **2024** — "Cybersecurity Guest Lecture", Universitas Brawijaya, Fakultas Vokasi
        - **2023** — "The P2P Botnet Threat Mitigation Lifecycle", IEEE Indonesia / Universitas Nusa Putra
        - **2023** — "Understanding the Botnet Threat Mitigation Lifecycle", TU Darmstadt (PNS: Protection in Networked Systems)
        - **2022** — "Introduction to Cyber Hygiene", Intel Security Conference
        - **2020** — "Botnet Mitigation Best Practices and System Evaluation", Universitas Brawijaya (DCNDS Workshop Series 2)
        - **2019** — "Cloud-Based Web Security Best Practices and System Configuration Overview", Bangladesh University of Engineering and Technology (DCNDS Workshop Series 1)
        - **2019** — "The Importance of Data Analytics in the Era of Industry 4.0", Universitas Brawijaya
        - **2018** — "Data Analytics with Pandas", Nehru Arts & Science College, Coimbatore, India
        - **2017** — "Advanced Monitoring of P2P Botnets", Bina Nusantara University (BINUS), Indonesia
        - **2017** — "Awareness of Internet Security in Digital Era", Universitas Brawijaya
    design:
      columns: '1'
  - block: markdown
    id: contact
    content:
      title: Contact
      subtitle: ''
      text: |-
        **Email:** kshankar [at] usm [dot] my

        **Phone:** +604 653 4632

        **Book an appointment:** [calendly.com/kshankar_usm](https://calendly.com/kshankar_usm)

        **Other ways to reach me:**
        - [Telegram](https://telegram.me/@skusm)
    design:
      columns: '1'
---
