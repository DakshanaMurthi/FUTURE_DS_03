🎓 College Event Feedback Analysis
Future Interns – Data Science & Analytics Task 3

This project analyzes student feedback collected from college events such as seminars, workshops, hackathons, cultural activities, and guest lectures. Using Python, pandas, visualization tools, and sentiment analysis, the goal is to extract meaningful insights to help improve future events.

🚀 Project Overview

Colleges conduct several events, but raw feedback is often unused.
This project transforms feedback data (ratings + comments) into actionable insights using:

Data Cleaning

Exploratory Data Analysis (EDA)

NLP-based Sentiment Analysis

Visualizations

Insights & Recommendations

📂 Dataset

The dataset contains 500 student responses collected via Google Forms.

Columns Included
Column	Description
Event_Name	Name of the event
Event_Type	Seminar, Workshop, Hackathon, etc.
Department	Department of the student (CSE, IT, ECE, etc.)
Rating	Rating given (1–5)
Comments	Written feedback
Sentiment_Score	Sentiment polarity generated using TextBlob
Sentiment	Classified as Positive / Neutral / Negative
🛠 Technologies & Libraries Used

Python, Google Colab

pandas – Data cleaning & manipulation

matplotlib / seaborn – Visualizations

TextBlob – Sentiment Analysis

WordCloud – Text visualization

📊 Key Steps Performed
✔ 1. Importing & Cleaning Data

Loaded CSV

Checked missing values

Cleaned columns

Added sentiment score & category

✔ 2. Exploratory Data Analysis (EDA)

Rating distribution

Department-wise average rating

Event-wise performance

Event Type comparison

✔ 3. Visualizations

Bar charts

Pie chart for sentiment

WordCloud

Violin plot

Radar/Spider chart for Event Types

✔ 4. Sentiment Analysis

Used TextBlob polarity score → Converted into:

Positive

Neutral

Negative

✔ 5. Summary & Recommendations

Generated insights to help event organizers improve planning, scheduling, and engagement.

⭐ Key Insights

Overall average rating: 3.45 → Students are generally satisfied.

AI Seminar was the top-rated event (3.67).

CSE Department showed highest satisfaction.

60% positive, 30.6% neutral, 9.4% negative feedback.

Students prefer Seminars and Hackathons over workshops.

WordCloud highlights positive mentions like AI, excellent, informative, interesting.

💡 Recommendations

Conduct more seminars & hackathons.

Improve workshops & lectures with interactive methods.

Address timing and clarity issues mentioned in comments.

Use department-wise feedback to customize events.

Combine ratings + sentiment for better decisions.

📁 Files Included

college_event_feedback.csv – Raw dataset

colab_notebook.ipynb – Complete analysis code

final_event_feedback_cleaned.csv – Cleaned output

Report.pdf – Final internship report

📌 How to Run This Project
1. Upload dataset to Google Colab
2. Run the notebook cells in order
3. Install dependencies:
    pip install textblob
    pip install wordcloud
4. Generate visualizations & sentiment insights
5. Export cleaned CSV if needed

👨‍💻 Author

Dakshanamurthi S
Data Science & Analytics – Future Interns Program

⭐ If You Like This Project

Please ⭐ star the repository and follow for more projects!
