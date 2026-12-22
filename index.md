---
layout: page
title: Home
permalink: /
---


## 🐷 Jeonghyeon Son [손 정현]
**Ph.D. Student in Animal Science (Swine Nutrition)**  

🐺 North Carolina State University  

📧 Email: [json7@ncsu.edu](mailto:json7@ncsu.edu)  
🔗 [Google Scholar](https://scholar.google.com/citations?user=FwQUdD4AAAAJ&hl=en&authuser=1) · 
[Scopus](https://www.scopus.com/authid/detail.uri?authorId=58131804100) · 
[LinkedIn](https://www.linkedin.com/in/jeonghyeon-son-107a10246/)



---
## 🔬 Research Interests
- Precision nutrition in swine  
- Nutrient digestibility, availability, and requirement modeling  
- Nutritional interventions and microbiota analysis for intestinal health

---

## 🎓 Education
- **Ph.D. in Animal Science**  
  <a href="https://sungwookim.wordpress.ncsu.edu/kimlab/" style="color:#CC0000">North Carolina State University</a>, Raleigh, NC, Jan 2025–Present  
- **M.S. in Animal Science**  
  <a href="http://pig.konkuk.ac.kr/" style="color:#00693E">Konkuk University</a>, Seoul, South Korea, Aug 2023  
- **B.S. in Animal Science and Technology**  
  Konkuk University, Seoul, South Korea, Aug 2021

---
  

## 🏆 Awards & Scholarships
- **2026** — 2026 CFIA Scholarship - Carolina Feed Industry Association
- **2026** — Julius D. Gwaltney Endowment Travel Award - North Carolina State University
- **2026** — Pinnacle Award - International Ingredient Corporation
- **2026-2027** — James A. Graham Scholarship - North Carolina State University
- **2025** — University Graduate Fellowship - North Carolina State University
- **2021-2022** — KU Excellent Research Scholarship (Type A) - Konkuk University


---
## 📚 Publications
**Latest Publications:**
{% assign pubs = site.data.publications | where: "status", "published" | reverse | sort: "year" | reverse %}
{% assign pub_total = pubs | size %}
{% for pub in pubs limit:3 %}
- **{{ pub_total | minus: forloop.index0 }}.** {{ pub.authors | replace: 'Son J', '<strong>Son J</strong>' }}. {{ pub.year }}. {{ pub.title }}. *{{ pub.journal }}*{% if pub.volume %} {{ pub.volume }}{% endif %}{% if pub.pages %}:{{ pub.pages }}.{% endif %}{% if pub.link %} [🔗]({{ pub.link }}){% endif %}
{% endfor %}

[**View All Publications →**](/publication/)







