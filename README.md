# Hi, I'm Boyina Naga Navadeep Sai 👋

**B.Tech Data Science student · Data analytics intern at Workora · Python, pandas, scikit-learn**

Third year · He/Him · Tekkali, Andhra Pradesh, India

[![Live app](https://img.shields.io/badge/Live_app-workora--dashboard.streamlit.app-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://workora-dashboard.streamlit.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Boyina_Naga_Navadeep_Sai-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/boyina-naga-navadeep-sai-0089a6355)

---

## About me

- 🎓 Third-year B.Tech Data Science student at Acharya Nagarjuna University (ANU)
- 📊 Data analytics intern at Workora — all eight internship tasks completed, seven verified
  at 95/100, the final one awaiting review
- 🧪 I work end to end: clean the data, document every decision, analyse it, then ship something
  that runs
- 🌱 Currently going deeper into statistics for experiments and applied machine learning
- 🎯 Looking for data analytics / data science internships where the work can be checked, not
  just presented

I am a student and an intern, not a specialist. Everything below is work I can show.

---

## Workora Data Analytics internship

A virtual internship of eight tasks. Tasks 1–7 are complete and verified, each scored 95/100 on
the Workora review dashboard. Task 8, the predictive churn model, is submitted and awaiting review.

Each project below states its method, its numbers and — where it applies — what the data could not
support. Task 1 is not described here.

### Task 2 — Data Cleaning & Structural Validation
Cleaned a deliberately messy customer dataset: duplicate removal, missing-value handling with
written reasoning, date and categorical standardisation, and data-type validation. The main
judgement call was imputing missing `TotalCharges` from `MonthlyCharges × Tenure` rather than
dropping rows, so the churn rate would not be biased by the customers removed.

`Python` · `pandas`

### Task 3 — Customer Churn Analysis
Calculated the baseline churn rate, customer lifetime value (CLV), MRR loss, and churn broken
down by contract type, tenure and payment method — delivered as a PDF analytics report with
visualisations and recommendations rather than a notebook.

`pandas` · `Matplotlib` · `ReportLab`

### Task 4 — Web Traffic Analytics
900 website sessions across 6 traffic sources and 6 landing pages, delivered as a 12-page PDF
dashboard: bounce rate 4.89%, average session duration 243.49 s, pageviews per session 3.45, and
a registration funnel of 900 sessions → 277 starts → 166 completions (18.44% conversion, 59.93%
form completion).

Funnel performance was then broken out by source, landing page, device, region and campaign.
The finding worth the report: **Google Organic was the largest source at 29.4% of traffic and
converted worst at 15.47%**, while Email completed 73.17% of the forms its visitors started.
Mobile converted 17.54% against desktop 21.84%, and the gap sat almost entirely in organic search
(22.97% desktop vs 12.64% mobile).

`pandas` · `Matplotlib` · `ReportLab`

### Task 5 — Geospatial Data Analysis
Mapped 400 regional market records across 10 Indian cities and 9 states against a real India
boundary GeoJSON: a state-level choropleth and a city bubble map. Engineered a weighted
Underserved Opportunity Score from demand, competition, conversion, acquisition cost and income.
Top three underserved markets: **Hyderabad (70.6), Chennai (67.0), Ahmedabad (59.1)**.

The dataset has no postal code and no revenue field, so lead volume and cost per lead were used
as stated proxies — recorded in the report rather than glossed over.

`pandas` · `Matplotlib` · `GeoJSON`

### Task 6 — Interactive Dashboard · [live app](https://workora-dashboard.streamlit.app/) · [repo](https://github.com/boyinanaganavadeepsai-cell/workora-dashboard)
A five-page Streamlit dashboard over four synthetic datasets: acquisition and engagement,
regional demand with a map, customer retention, and a checkout experiment — plus a data-notes
page that publishes the live cleaning log.

The four datasets share no key, so they are deliberately **not** joined; each KPI card names its
source dataset instead. Deployed free on Streamlit Community Cloud. **Verified at 95/100.**

`Streamlit` · `Plotly` · `pandas`

### Task 7 — A/B Testing & Hypothesis Testing
Designed and analysed a checkout experiment with 1,200 visitors, 600 per arm. Control converted
9.50%, the variant 11.83% — +2.33 percentage points, +24.6% relative.

A two-sample z-test gave z = 1.309, p = 0.190, with chi-square confirming the same; the 95%
confidence interval of [-1.16, +5.82] pp included zero. Post-hoc power was only 26% and the
minimum detectable effect 4.74 points, so the result was reported as **inconclusive, not a win**,
with a recommendation to extend the test to roughly 2,743 visitors per arm.

The lift sat entirely in checkout completion, not in checkout starts — which is what the
significance test could not tell you on its own.

`SciPy` · `statistics`

### Task 8 — Predictive Churn Analysis · [repo](https://github.com/boyinanaganavadeepsai-cell/workora-churn-model)
A reproducible scikit-learn pipeline: One-Hot encoding and MinMax scaling inside a
`ColumnTransformer` within a `Pipeline`, a stratified 80/20 split, and three models compared with
balanced class weights. Encoding and scaling are fitted on training rows only, so test information
cannot leak in.

| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| **Logistic Regression** | 0.573 | 0.701 | 0.631 | **0.681** |
| Random Forest | 0.597 | 0.642 | 0.619 | 0.679 |
| Decision Tree | 0.538 | 0.731 | 0.620 | 0.658 |

Random Forest was within two thousandths of Logistic Regression and the cross-validated scores
overlap within one standard deviation, so the simpler interpretable model was chosen. The model
reaches 65.6% accuracy against a 58.1% "nobody churns" baseline.

Per-customer probabilities were exported in Low / Medium / High risk bands that separated
customers sharply — **16.1%, 38.0% and 63.1% actual churn**. Top drivers: late payments, contract
type and tenure. The notebook is self-contained with the dataset embedded, so it runs top to
bottom with one click.

`scikit-learn` · `pandas` · `NumPy` · `Jupyter Notebook`

---

## Repositories

| Repo | What's in it |
|---|---|
| [**workora-dashboard**](https://github.com/boyinanaganavadeepsai-cell/workora-dashboard) | The Streamlit app, data preparation scripts and four synthetic datasets — [live here](https://workora-dashboard.streamlit.app/) |
| [**workora-churn-model**](https://github.com/boyinanaganavadeepsai-cell/workora-churn-model) | Self-contained notebook, a 9-page PDF report, and the exported per-customer risk scores |

---

## Other work

**Suspicious Activity Recognition** — an individual hands-on AI/ML project on video-based activity
classification, built during the Science and Translational Research Workshop at IIT Kharagpur.

---

## Certifications & learning

| Course | Detail |
|---|---|
| **Introduction to Large Language Models (LLMs)** | NPTEL, 12-week course offered by IIT Madras (Jul–Oct 2026) — Elite Certificate, 4 credits · [verify](https://nptel.ac.in/verify/NOC-8P6Q-XWK1-QYK3Z) |
| **Science and Translational Research Workshop** | IIT Kharagpur — research methodology, model development and practical implementation |

---

## Beyond code

**National Service Scheme (NSS) volunteer**

- Completed a 7-day NSS camp — community service and volunteer activities.
- Served as an NSS volunteer during the 2nd Ordinary Elections of the Mangalagiri-Tadepalli
  Municipal Corporation on 26 November 2026, managing the approach road at Mandal Parishad
  Upper Primary School, Kunchaanapalli, Kolanukonda — guiding voters and coordinating crowd
  movement with five other volunteers.

---

## GitHub at a glance

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=boyinanaganavadeepsai-cell&show_icons=true&hide_border=true&include_all_commits=true&count_private=true&theme=tokyonight" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=boyinanaganavadeepsai-cell&layout=compact&hide_border=true&theme=tokyonight" alt="Top languages" />
</p>

---

## Connect

<p>
  <a href="https://github.com/boyinanaganavadeepsai-cell"><img src="https://img.shields.io/badge/GitHub-boyinanaganavadeepsai--cell-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/boyina-naga-navadeep-sai-0089a6355"><img src="https://img.shields.io/badge/LinkedIn-Boyina_Naga_Navadeep_Sai-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:boyinanaganavadeepsai@gmail.com"><img src="https://img.shields.io/badge/Email-boyinanaganavadeepsai%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

Open to data analytics and data science internships — on-site, hybrid or remote.
