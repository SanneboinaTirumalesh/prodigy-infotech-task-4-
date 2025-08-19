# prodigy-infotech-task-4-
#  Task 04 - Sentiment Analysis on Social Media Data

##  Project Overview
This project analyzes and visualizes **sentiment patterns in social media data** to understand public opinion and attitudes towards specific topics or brands.  

We use a **Twitter dataset** containing labeled tweets (Positive, Negative, Neutral, Irrelevant) and apply **text cleaning, sentiment analysis, and visualization** techniques.

---

##  Dataset
We use the dataset: **`twitter_training.csv`**  
The dataset contains four columns:  

- **id** → Unique identifier for each tweet  
- **entity** → The brand, topic, or entity being discussed  
- **sentiment** → The actual sentiment label (`Positive`, `Negative`, `Neutral`, `Irrelevant`)  
- **text** → The tweet content  

 Sample Dataset: [Prodigy InfoTech GitHub](https://github.com/Prodigy-InfoTech/data-science-datasets/tree/main/Task%204)

---

##  Installation & Requirements
Make sure you have Python 3.x installed. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn wordcloud scikit-learn nltk
