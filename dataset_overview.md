# 🧠 Mental Health in Tech Survey — Dataset Overview

This dataset comes from the **Open Sourcing Mental Illness (OSMI)** project, which surveys people working in the **tech industry** to understand mental health issues, treatment patterns, and workplace attitudes.

---

## 📊 Dataset Summary

The dataset contains responses from tech workers about their **mental health**, **workplace environment**, and **demographics**.

It can be used for:
- **Exploratory analysis** (attitudes toward mental health)
- **Predictive modeling** (e.g., predicting if someone seeks treatment)
- **Workplace insights** (factors affecting openness and support)

---

## 🧾 Columns and Descriptions

| Column | Meaning | Type | Notes / Use |
|--------|----------|------|--------------|
| **Timestamp** | Date/time when the survey was completed | Date | Not useful for modeling → drop |
| **Age** | Respondent’s age | Numeric | Clean unrealistic ages (e.g., <18 or >100) |
| **Gender** | Gender identity | Categorical | Normalize values like "male", "M", "Man" → "Male" |
| **Country** | Country of residence | Categorical | Group by region or drop if too many unique values |
| **state** | US state (if applicable) | Categorical | Only applies to US respondents |
| **self_employed** | Whether the person is self-employed | Binary | May correlate with benefits and stress |
| **family_history** | Family history of mental illness | Binary | Often a strong predictor of treatment |
| **treatment** | Whether the person has sought treatment | **Target variable** | Use as label (Yes/No) |
| **work_interfere** | How often mental health interferes with work | Ordinal | (“Never”, “Rarely”, “Sometimes”, “Often”) |
| **no_employees** | Company size | Ordinal | e.g., “1–5”, “26–100”, “100–500” |
| **remote_work** | Works remotely | Binary | “Yes”/“No” |
| **tech_company** | Works in a tech company | Binary | Usually “Yes” |
| **benefits** | Employer offers mental-health benefits | Categorical | “Yes”, “No”, “Don’t know” |
| **care_options** | Awareness of mental health care options | Categorical | “Yes”, “No”, “Not sure” |
| **wellness_program** | Awareness of wellness programs | Categorical | Indicates company’s culture |
| **seek_help** | Knowledge of how to seek help | Categorical | “Yes”, “No”, “Don’t know” |
| **anonymity** | Is anonymity protected when seeking help? | Categorical | “Yes”, “No”, “Don’t know” |
| **leave** | Ease of taking mental health leave | Ordinal | “Very easy”, “Somewhat difficult”, etc. |
| **mental_health_consequence** | Perceived consequences of discussing mental health | Categorical | “Yes”, “No”, “Maybe” |
| **phys_health_consequence** | Consequences of discussing physical health issues | Categorical | Compare with above |
| **coworkers** | Comfort discussing mental health with coworkers | Categorical | “Yes”, “No”, “Some of them” |
| **supervisor** | Comfort discussing with supervisor | Categorical | “Yes”, “No”, “Some of them” |
| **mental_health_interview** | Would discuss mental health in a job interview | Categorical | Workplace openness |
| **phys_health_interview** | Would discuss physical health in interview | Categorical | Compare with above |
| **mental_vs_physical** | Is mental health as important as physical health? | Categorical | “Yes”, “No”, “Don’t know” |
| **obs_consequence** | Observed negative consequences for others | Binary | “Yes”/“No” |
| **comments** | Free-text remarks | Text | Drop or use for NLP later |

---

## 🎯 Common Analysis or ML Goals

| Goal | Example Features |
|------|-------------------|
| **Predict who seeks treatment** | `family_history`, `work_interfere`, `benefits`, `leave`, `anonymity`, `care_options`, etc. |
| **Find factors affecting work interference** | Analyze `work_interfere` vs. company size, benefits, remote work, supervisor openness |
| **Explore workplace culture** | Compare `mental_health_consequence`, `coworkers`, `supervisor` across countries |
| **Correlation heatmap** | Encode Yes/No/Maybe → 1/0/-1 and analyze relationships |

---

## ⚙️ Data Cleaning Recommendations

1. **Drop**: `Timestamp`, `comments`  
2. **Clean text**: Standardize values in `Gender`, `Country`, `state`  
3. **Handle missing**: Fill or drop missing values in `work_interfere`, `leave`, etc.  
4. **Encode categorical variables**: Use LabelEncoder or one-hot encoding  
5. **Filter unrealistic ages**: Keep respondents between 18–80 years  

---

## 💡 Example ML Use Case

**Objective:** Predict whether a person seeks mental health treatment  
**Target:** `treatment`  
**Potential Features:**
- `family_history`
- `work_interfere`
- `benefits`
- `leave`
- `anonymity`
- `care_options`
- `coworkers`
- `supervisor`
- `remote_work`

---

## 📁 Source
Dataset: [Mental Health in Tech Survey – OSMI (Kaggle)](https://www.kaggle.com/datasets/osmi/mental-health-in-tech-survey)  
Organization: **Open Sourcing Mental Illness (OSMI)**  
License: Open Data for educational and research purposes.

---
