# 5K Running Analysis

A personal data analysis project focused on analyzing daily 5 km running performance using Python and Pandas.  
The goal of this project is to track progress over time, study pacing patterns, and learn how to extract insights from time-based data.

---

## 📌 Project Overview

This project analyzes daily 5 km run data collected over time.  
For each run, split-wise pace data (per kilometer) and total completion time are logged and analyzed to understand performance trends, consistency, and improvement.

The dataset grows daily, making this a real-world time-series analysis project rather than a static dataset.

---

## 📊 Data Collected

Each run contains the following information:

- Date of the run
- Total time to complete 5 km
- Pace for each kilometer (Km 1 to Km 5)
- Average pace

All time and pace values are recorded in `00m00s` format and later converted into numeric values (seconds) for analysis.

---

## 🧠 Key Questions Explored

- Is my 5 km completion time improving over time?
- How consistent is my pacing across kilometers?
- Which kilometer is usually the slowest or fastest?
- Am I finishing strong or slowing down in the later kilometers?
- How do daily fluctuations compare to rolling averages?

---

## 🛠️ Tools & Technologies

- Python
- Pandas
- Matplotlib 
- Seaborn
- Google Colab

---

## 📈 Analysis Performed

- Data cleaning and time format conversion
- Descriptive statistics (mean, best, worst runs)
- Day-to-day performance changes
- Pacing consistency analysis
- Rolling averages for trend smoothing
- Time-series visualizations

---


## 🚀 Future Improvements

- Add fatigue and recovery indicators
- Weekly and monthly performance summaries
- Correlate performance with sleep, weight, or weather
- Automate report generation after each run

---

## 📚 Learning Outcomes
- The total time taken to complete the run has been improving overtime.
- Observing the pacing pattern, 2nd km is generally the slowest km in most of the runs and 4th km is the fastest.
- Average time for 5kms: 26 mins 4 secs
- Slowest time for 5kms: 28 mins 12 secs
- Fastest time for 5kms: 24 mins 8 secs
- Standard Deviation: 1m24s
- The standard deviation suggests that my pacing and endurance are reasonably stable. There are no extreme fatigue spikes or random collapses.
- There are few days where the pace of todays run was slower than yesterday's which indicates a lack of good pacing strategy which is further verified by the lineplot of standard deviation for each run which shows significant spikes and collapses.
- Upon calculating the correlation coefficient of time taken with pace of each km, it was visible that 3rd km has the highest correlation with time which means i need to focus on improving pace during the 3rd km.
-  Observing the split difference chart, most of the days the second half of the run is faster than first half, but there are also days where it is opposite, which also explains the lack of pacing strategy.
- Upon observing the rolling average for average pace it indicates positive progress meaning the pace is improving and thus the time taken to complete the run also is improving.
---

## 📎 Notes

This is a personal learning project and the data reflects individual running performance.


