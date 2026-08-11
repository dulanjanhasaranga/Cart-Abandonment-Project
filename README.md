# Reducing Cart Abandonment for an E-Commerce Store
### A Business Analyst Case Study

This project simulates the work of a Business Analyst investigating why an e-commerce store loses the majority of its potential sales at checkout, and recommending a data-backed fix. It follows the full BA workflow: problem framing, stakeholder analysis, data investigation, requirements documentation, and a final recommendation.

---

## The Problem

Online shoppers routinely add items to their cart and leave before completing the purchase. For this project, I analyzed a real funnel dataset of **90,400 site visitors** moving through an e-commerce checkout flow — and the numbers were worse than the industry average.

| Stage | Users Reached | % of Visitors | Drop-off from Previous Stage |
|---|---|---|---|
| Home Page | 90,400 | 100.00% | – |
| Search Page | 45,200 | 50.00% | 50.00% |
| Payment Page | 6,030 | 6.67% | 86.66% |
| Confirmation (Purchase) | 452 | 0.50% | 92.50% |

**Why this matters financially:** the store has already paid to acquire every one of these visitors (through ads, SEO, or promotions). When a visitor abandons at checkout, that acquisition cost is lost with zero return — and the sale was one step away from closing. Recovering even a small percentage of this gap increases revenue without spending anything more on marketing.

---

## Key Insight: The Initial Assumption Was Wrong

Before running the numbers, the working assumption — consistent with common industry patterns — was that **mobile checkout friction** was the primary driver of abandonment.

The data said otherwise:

| Device | Visitors | Conversion Rate (Home → Confirmation) |
|---|---|---|
| Desktop | 60,200 | 0.25% |
| Mobile | 30,200 | **1.00%** |

Despite Desktop having **2x the traffic**, Mobile converts at roughly **4x the rate**. This reversed the project's priority: instead of assuming mobile needed the fix, the recommendation shifted to investigating the Desktop checkout experience specifically — a clear example of letting data override assumption before finalizing a recommendation.

---

## Recommendations

1. **Show shipping cost upfront** — display estimated shipping at cart review, not at the final payment step, to remove late-stage price shock.
2. **Add guest checkout** — remove mandatory account creation, the largest single friction point in the current flow.
3. **Combine shipping & payment** — merge two steps into one to shorten the path to purchase.
4. **Investigate Desktop UX** — run a targeted usability review before assuming mobile is the priority.

---

## Repository Contents

| File | Description |
|---|---|
| `01_BRD.docx` | Business Requirements Document — problem statement, scope, stakeholders, functional requirements, success metrics |
| `02_Appendix_A_Stakeholder_Personas.docx` | Four stakeholder personas (Customer, Marketing, Operations, Support) with pain points tied to the funnel data |
| `03_Appendix_B_Funnel_Data_Analysis.xlsx` | Full funnel analysis workbook — raw data, formula-driven summary tables, and charts |
| `04_Appendix_C_Process_Maps.docx` | AS-IS and TO-BE checkout process diagrams |
| `05_Appendix_D_User_Stories.docx` | User stories with acceptance criteria, traced to each functional requirement |
| `06_Final_Recommendation_Deck.pptx` | 6-slide executive presentation summarizing problem, evidence, insight, and recommendation |
| `07_Interview_Talk_Track.md` | A rehearsed talking-point script for presenting this project verbally |

---

## Tools Used

- **Excel** — funnel data merging, pivot-style analysis, formula-driven summaries, charts
- **Microsoft Word** — BRD, personas, process maps, user stories
- **PowerPoint** — final recommendation deck
- **draw.io-style diagramming** — AS-IS / TO-BE process maps

---

## Data Source

Funnel dataset: [E-commerce Website Funnel Analysis](https://www.kaggle.com/datasets/aerodinamicc/ecommerce-website-funnel-analysis) (Kaggle, public dataset).

---

*This is a self-directed case study built to practice and demonstrate core Business Analyst skills: requirements gathering, stakeholder analysis, data-driven decision making, and clear technical documentation.*
