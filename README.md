# My Capstone Project 2025 – ITAI 2277

This is my official repository for my **Final Assignment: Fall 2025** for **ITAI 2277**, taught by **Professor Anna Devarakonda**.

I created this repo to track everything I’m building for my capstone. My goal is to show what I’ve learned in the program and turn it into one complete, working AI/ML project that can be downloaded, installed, and tested easily.

---

## 1. Project Overview

**Project Title:** AI Salon Scheduling and Insights System  

My name is **Jesus Gudino**, and this project represents what I’ve learned during my degree. I’m building a system that brings together multiple AI/ML skills, good coding practices, and clear documentation. Everything inside this repo will help demonstrate that I’m ready for real-world AI/ML work.

In this project, I use my experience running a salon to design and build a smart scheduling and insights tool. The idea is to help small salons (or any appointment-based business) manage bookings better, reduce no-shows, and understand client patterns using data.

---

## 2. What I Plan To Build

Here’s what I plan to complete in this repo as I work through the project:

- A clear project plan and problem statement  
- Data collection or sample data (depending on project needs)  
- Data cleaning and basic exploratory analysis  
- Model training and evaluation  
- A working demo or simple interface to show results  
- Final presentation slides and written documentation  
- A public GitHub repo that is easy to install and test

I’ll update these items as I go.

---

## 3. Problem I Am Solving

At my salon, it can be hard to balance the schedule, avoid empty time slots, and prevent overbooking. No-shows and last-minute changes also hurt the business and waste staff time.

In this project, I want to:

- Use past appointment data to spot patterns  
- Predict busy times and quieter times  
- Help reduce no-shows and gaps in the schedule  
- Give simple insights that owners and managers can understand

Even though I am using a salon as the example, the same ideas could work for other appointment-based businesses.

---

## 4. What My System Will Do

My finished project will aim to:

1. **Store and load appointment data** (real or sample data).  
2. **Clean and prepare the data** so it can be used by AI/ML models.  
3. **Train one or more models** to predict helpful things, such as:  
   - Which appointments are more likely to be no-shows  
   - Which time slots are usually in high demand  
4. **Show simple reports and charts** so a user can understand the results.  
5. **Offer basic recommendations**, such as:  
   - Good times to add promotions  
   - Times of day or week where overbooking might make sense  
   - Clients who may need reminder messages

---

## 5. Technologies I Plan To Use

I plan to use these tools and libraries (this list may grow as I work):

- **Python 3**  
- **Jupyter Notebooks** for experiments and exploration  
- **pandas, NumPy** for working with data  
- **scikit-learn** (and possibly other ML libraries) for modeling  
- **matplotlib / seaborn** or similar for charts  
- A simple **web or command-line interface** (for example, Streamlit or a basic Flask app) to demo the project  
- **Git and GitHub** for version control and sharing the code

---

## 6. Repository Structure

This is the structure I plan to use for the repo:

```text
ITAI2277_Capstone_Fall2025/
├─ data/
│  ├─ raw/           # Original or sample data
│  └─ processed/     # Cleaned data ready for modeling
├─ notebooks/
│  ├─ 01_data_exploration.ipynb
│  ├─ 02_feature_engineering.ipynb
│  └─ 03_model_training.ipynb
├─ src/
│  ├─ data_loader.py
│  ├─ preprocess.py
│  ├─ train_model.py
│  └─ evaluate.py
├─ app/
│  └─ app.py         # Simple demo app or interface (planned)
├─ models/
│  └─ saved_models/  # Trained model files (if needed)
├─ requirements.txt
└─ README.md
