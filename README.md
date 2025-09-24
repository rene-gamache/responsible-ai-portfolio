# 🧠 Responsible AI Audit Portfolio

This repository showcases a series of **Responsible AI audits** I conducted.
Each project includes a **Model Card**, a **one-page cover sheet**, the **Jupyter notebook** used for analysis, and a **slide deck/PDF summary**.

---

## 📑 Projects

| Project | Description | Key Artifacts |
|---------|-------------|---------------|
| [Adult Income Model Audit](./adult_income) | Classification model predicting income bracket, evaluated for fairness across gender & race. | [Model Card](./adult_income/model_card.md) • [Notebook](./adult_income/notebook.ipynb) • [Cover Sheet PDF](./adult_income/cover_sheet.pdf) • [Slide Deck PDF](./adult_income/slide_deck.pdf) |
| [Toxic Comment Classifier Audit](./toxic_comments) | Text classifier detecting toxicity in comments, evaluated for linguistic bias. | [Model Card](./toxic_comments/model_card.md) • [Notebook](./toxic_comments/notebook.ipynb) • [Cover Sheet PDF](./toxic_comments/cover_sheet.pdf) • [Slide Deck PDF](./toxic_comments/slide_deck.pdf) |
| [Credit Risk Model Audit](./credit_risk) | Credit scoring model, tested for fairness metrics & explainability. | [Model Card](./credit_risk/model_card.md) • [Notebook](./credit_risk/notebook.ipynb) • [Cover Sheet PDF](./credit_risk/cover_sheet.pdf) • [Slide Deck PDF](./credit_risk/slide_deck.pdf) |

*(Add more rows as you build more audits.)*

---

## 🗂️ Repository Structure

    responsible-ai-portfolio/
    ├── README.md
    ├── adult_income/
    │   ├── notebook.ipynb
    │   ├── model_card.md
    │   ├── cover_sheet.pdf
    │   └── slide_deck.pdf
    ├── toxic_comments/
    │   ├── notebook.ipynb
    │   ├── model_card.md
    │   ├── cover_sheet.pdf
    │   └── slide_deck.pdf
    └── credit_risk/
        ├── notebook.ipynb
        ├── model_card.md
        ├── cover_sheet.pdf
        └── slide_deck.pdf

---

## 🛠️ Tools & Libraries Used

- Python 3.10+, Jupyter
- scikit-learn, pandas, matplotlib
- fairlearn / Aequitas
- SHAP / LIME
- Optional: Streamlit / Gradio dashboards

---

## 📬 Contact / Feedback

Feel free to open an issue or reach out via [LinkedIn](https://www.linkedin.com/) if you have questions or want to collaborate on Responsible AI audits.
