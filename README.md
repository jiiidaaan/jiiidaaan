<h1 align="center">Hi 👋, I'm Jayden</h1>
<h3 align="center">Domain Analyst · BSc Data Science, University of Exeter</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/khai-yuan-kam-0a963a271/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3B9zVytE97SEqyaHMzRlzZsw%3D%3D">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:Kkyuan0311@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
</p>

---

## 👨‍💻 About Me

- 🧑🏻‍🎓 Final-year BSc Data Science student at the University of Exeter
- 📊 Interested in solving problems using data, in any domain
- 🤖 Interested in implementing AI as a tool for analysis: I build my own agent skills for cleaning data, exploring it and tracing problems to their root cause
- 🧑🏻‍💻 For fun, I build things end to end, from raw data to a tool someone can use
- 📷 Hobbyist photographer

---

## 🛠️ Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" />
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
</p>

---

# 🚀 Projects

<!--
  PROJECT ENTRY TEMPLATE: copy into a section below.

### <emoji> [Project Name – Short Description](https://github.com/jiiidaaan/REPO)
> One or two sentences: the problem, the data, and what came out of it.

- What you did (cleaning, modelling, building)
- The key finding or result, with a number if you have one
- 🔗 [Live Demo](URL)
- **Tech:** Python · pandas · ...
-->

## 📊 Analytics

### 📦 [Priced Too Close to Cost – Supply Chain Margin Analysis](https://github.com/jiiidaaan/Supply-Chain-Margin-Analysis)
> Exploratory margin analysis of 20,000 sales orders for a distributor selling 200 products from 100 suppliers. Traced every loss-making order to one cause: 42 products priced too close to their unit cost for a standard discount to stay profitable.

- Cleaned and validated 5 tables, logging every cleaning decision with its reason
- Built metric trees to root-cause each pattern, backing every node with a check script, and used Shapley splits to attribute margin gaps to their drivers
- Found that the 42 low-markup products earn a 3.6% margin (vs 43.2% for the rest) and account for all 1,346 loss-making orders, because prices pass through only about half of any difference in cost
- Tested findings against noise with permutation tests, regression and z-scores
- Wrote prioritised recommendations and a separate [stakeholder report](https://github.com/jiiidaaan/Supply-Chain-Margin-Analysis/blob/main/analysis/findings.pdf)
- Built a separate [executive dashboard](https://github.com/jiiidaaan/Supply-Chain-Margin-Analysis#dashboard) tracking six supply chain health metrics against illustrative monthly targets, with filterable detail pages for sales & margin, orders & shipping, and suppliers
- 🔗 [Live Demo](https://dashboard-olive-omega-13.vercel.app)
- **Tech:** Python · pandas · NumPy · matplotlib · React · TypeScript · shadcn/ui · Recharts

### 🛍️ [Kaizen Clothing – Pop-Up Retail Analyst Case Study](https://github.com/jiiidaaan/Kaizen-Clothing-Pop-Up)
> Two analyst briefs for a pop-up clothing brand in Brunei, worked on 500k messy point-of-sale lines across 220 events: how the event calendar performs, and whether discount codes earn back the margin they give away. The dataset is fictional, generated to practise a full analysis end to end.

- **Event cadence:** found that revenue fell 21% in 2027 while event count rose, so the decline was in revenue per event; two-day events earn about the same as one-day events, halving revenue per event-day
- **Discounts:** showed that codes gave away $1.45M of gross profit with no lift in units sold, and that 92.5% of discount dollars went on sales outside each code's own terms, a till problem rather than individual staff
- Cleaned deliberately messy POS data (missing timestamps, duplicate rows, conflicting code definitions, Transaction IDs that don't group real baskets), logging every fix
- Built and deployed an interactive KPI dashboard with a pytest suite, and wrote a [stakeholder report](https://github.com/jiiidaaan/Kaizen-Clothing-Pop-Up/blob/main/analysis/findings.pdf)
- 🔗 [Live Demo](https://kaizen-clothing-pop-up.onrender.com)
- **Tech:** Python · pandas · NumPy · Plotly · SQL · Excel · pytest · Render

---

## 🧱 Software & Full-Stack

### 🍃 [Campus Carbon Challenge – Carbon Tracking & Gamified Sustainability System](https://github.com/Pure1359/DeepCurrent-Project)
> University of Exeter team project: a full-stack web app that helps users understand and reduce their carbon footprint through a gamified challenge system, combining carbon emissions modelling, user interaction and data visualisation.

- **Role:** Data lead, responsible for designing and managing the database
- Developed the CO₂e calculation for the energy category using UK government conversion factors
- Documented the database design so the back-end team could implement it directly
- Supported the dashboard's data outputs
- **Tech:** Flask · MySQL · pytest

---

<!--
## 🤖 Machine Learning

(add entries here)

---
-->

<!--
## 🎯 Passion Projects

(add entries here)

---
-->

<p align="center">
  <i>⭐ Star my repos if you find them useful!</i>
</p>
