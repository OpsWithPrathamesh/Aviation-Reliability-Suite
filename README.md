\# Aviation Reliability \& Operational Economics Suite



> \*"Connecting engineering excellence to operational reliability and financial performance."\*



\## 1. Executive Summary

This portfolio demonstrates an end-to-end data strategy for airline technical operations. Moving beyond simple reporting, this suite integrates \*\*Operational Economics\*\* (Cost of Delay), \*\*Engineering Forensics\*\* (NLP on Maintenance Logs), \*\*Predictive Maintenance\*\* (Machine Learning for RUL), and \*\*Strategic Risk Modeling\*\*.



\*\*The Goal:\*\* Minimize "Aircraft on Ground" (AOG) events and optimize maintenance provisioning using public FAA/BTS data and NASA turbofan simulation data.



---



\## 2. Project Breakdown



\### Pillar I: Operational Economics (The Cost of Unreliability)

\*\*Objective:\*\* Quantify the financial impact of mechanical delays using BTS On-Time Performance data.

\* \*\*Method:\*\* Developed a "Maintenance Proxy" logic (`CarrierDelay > 120 mins`) to isolate mechanical failures from general delays.

\* \*\*Key Insight:\*\* Regional networks are the vulnerability. Small stations like \*\*Elmira (ELM)\*\* showed a 15.8% failure rate vs. <1% for major hubs.

\* \*\*Financial Impact:\*\* Identified a "Lemon List" of specific aircraft (e.g., N823SK) responsible for >$1.5M in delays in a single month.

\* \*\*Tools:\*\* Python, Pandas, Network Propagation Analysis.

\* \[📂 View Analysis](01\_Operational\_Economics/)



\### Pillar II: Engineering Forensics (SDR Text Mining)

\*\*Objective:\*\* Automate the categorization of Service Difficulty Reports (SDRs) to identify root causes.

\* \*\*Method:\*\* Applied Natural Language Processing (NLP) to unstructured mechanic logs.

\* \*\*Key Insight:\*\* The "Pre-cool Valve" was identified as the dominant failure mode (20% of top failures) in the pneumatic system, correlating with the specific fleet type analyzed.

\* \*\*Visualization:\*\* Generated Word Clouds and frequency distributions to highlight recurring component failures.

\* \*\*Tools:\*\* NLTK, Regex, Text Analytics.

\* \[📂 View Analysis](02\_Engineering\_Forensics/)



\### Pillar III: Predictive Maintenance (RUL Prediction)

\*\*Objective:\*\* Move from reactive to predictive maintenance by forecasting Remaining Useful Life (RUL).

\* \*\*Method:\*\* Trained a Machine Learning Regressor (Random Forest/XGBoost) on the NASA CMAPSS Turbofan dataset.

\* \*\*Key Insight:\*\* The model successfully identified "Sensor 11" and "Sensor 12" as leading indicators of engine failure, achieving an RMSE (error rate) low enough to predict failures 15+ cycles in advance.

\* \*\*Strategic Value:\*\* Allows for "Just-in-Time" engine removal, preventing in-service failures while maximizing asset life.

\* \*\*Tools:\*\* Scikit-Learn, NASA CMAPSS Data.

\* \[📂 View Analysis](03\_Predictive\_Maintenance/)



\### Pillar IV: Strategic Risk Systems (Reliability Engineering)

\*\*Objective:\*\* Quantify the probability of failure for fleet planning and spare parts provisioning.

\* \*\*Method:\*\* Calculated failure probability distributions using historical SDR data.

\* \*\*Key Insight:\*\* Established a "Risk Score" for different aircraft zones. The "Fuselage" (Zone 53) and "Equipment/Furnishings" (Zone 25) showed the highest frequency of reporting, guiding inventory allocation.

\* \*\*Recommendation:\*\* Shifted spare parts allocation logic from "Equal Distribution" to "Risk-Weighted Distribution."

\* \*\*Tools:\*\* Probability Theory, Reliability Risk Matrices.

\* \[📂 View Analysis](04\_Strategic\_Risk\_Systems/)



---



\## 3. Technical Stack

\* \*\*Languages:\*\* Python 3.9+

\* \*\*Data Manipulation:\*\* Pandas, NumPy

\* \*\*Machine Learning:\*\* Scikit-Learn (Random Forest, Linear Regression)

\* \*\*NLP:\*\* NLTK, Regular Expressions

\* \*\*Visualization:\*\* Matplotlib, Seaborn



\## 4. Conclusion

This suite proves that data analysis is not just about charts—it is about \*\*Operational Reliability\*\*. By integrating cost data, text logs, and sensor telemetry, we can transition from "fixing broken planes" to "managing fleet health."

