# Piotr Drużdżel

Data engineer and data scientist in Munich and Warsaw. I build data pipelines, models and small services, and I measure how well they work. The oldest projects here come from my time in aerospace engineering at TU Delft.

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/piotr-druzdzel/KBE-Lisp-Application-TU-Delft"><img src="images/kbe.png" alt="Six aircraft drawn by the application"></a><br>
<b><a href="https://github.com/piotr-druzdzel/KBE-Lisp-Application-TU-Delft">38 numbers in, an aircraft out</a></b><br>
Lisp turns one text file into a complete aircraft with a sized tail, drawings and a CAD model. TU Delft, grade 9.5 out of 10.
</td>
<td width="33%" valign="top">
<a href="https://github.com/piotr-druzdzel/MLOps-with-FastAPI-Docker-PostgreSQL"><img src="images/mlops.png" alt="Line chart: the model that is never replaced fades, the released ones do not"></a><br>
<b><a href="https://github.com/piotr-druzdzel/MLOps-with-FastAPI-Docker-PostgreSQL">When should a live model be replaced?</a></b><br>
A service on FastAPI, PostgreSQL and Docker that trains itself again and releases a model only if it is better by more than noise.
</td>
<td width="33%" valign="top">
<a href="https://github.com/piotr-druzdzel/PySpark-NYC-Congestion-Pricing"><img src="images/taxi.png" alt="Line chart: speed of trips in the charged area of New York from 2023 to 2026 against 16 other parts of the city"></a><br>
<b><a href="https://github.com/piotr-druzdzel/PySpark-NYC-Congestion-Pricing">Did a toll make New York faster?</a></b><br>
1.09 billion taxi and app trips, compared in PySpark: 3.6% ahead of the rest of the city in early 2025, 3.0% behind since July 2026.
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/piotr-druzdzel/Deep-Learning-CNN"><img src="images/cnn.png" alt="Two chest X-rays with the regions that decided the answer"></a><br>
<b><a href="https://github.com/piotr-druzdzel/Deep-Learning-CNN">What does an X-ray network learn?</a></b><br>
The classic COVID-19 setup still scores 95% with the lungs blacked out. An honest one, inside one hospital, gets 74%.
</td>
<td width="33%" valign="top">
<a href="https://github.com/piotr-druzdzel/Wing-Design-Optimization-TU-Delft"><img src="images/wing.png" alt="The reference wing in grey and the optimised wing in blue"></a><br>
<b><a href="https://github.com/piotr-druzdzel/Wing-Design-Optimization-TU-Delft">A wing that needs 13% less fuel</a></b><br>
Aerodynamics, structures and performance of an airliner wing in one optimisation: 45 variables, two minutes on a laptop.
</td>
<td width="33%" valign="top">
<a href="https://github.com/piotr-druzdzel/Bash-Weather-Forecast-Accuracy"><img src="images/weather.png" alt="Line chart: the error of a weather forecast by days ahead"></a><br>
<b><a href="https://github.com/piotr-druzdzel/Bash-Weather-Forecast-Accuracy">How far ahead is a forecast any good?</a></b><br>
Five weather models against the thermometers of 12 airports. From the download to the charts it is all Bash and awk.
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/piotr-druzdzel/ETL-Property-Data-Pipeline"><img src="images/etl.png" alt="Table of wrong lines and how each was repaired or flagged"></a><br>
<b><a href="https://github.com/piotr-druzdzel/ETL-Property-Data-Pipeline">Four messy deliveries, one register</a></b><br>
Of 104,403 wrong values, 88% are put right and 10% are marked. None of the 4.6 million good ones comes out wrong.
</td>
<td width="33%" valign="top">
<a href="https://github.com/piotr-druzdzel/PII-Redaction-for-PDF"><img src="images/pii.png" alt="An invoice with personal data found and removed"></a><br>
<b><a href="https://github.com/piotr-druzdzel/PII-Redaction-for-PDF">Personal data, really removed</a></b><br>
Rules and open models find names, addresses and numbers in PDF files. Then the tool tries to read them again.
</td>
<td width="33%" valign="top">
<a href="https://github.com/piotr-druzdzel/Data-Engineering-in-Cybersecurity"><img src="images/cyber.png" alt="Bar chart: what each public feed contributes"></a><br>
<b><a href="https://github.com/piotr-druzdzel/Data-Engineering-in-Cybersecurity">Blocklists that fail quietly</a></b><br>
A pipeline for feeds of harmful domains: 209,057 indicators in one model, and an alert when a list breaks or goes stale.
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/piotr-druzdzel/Semi-Supervised-Regression-with-Bus-Data"><img src="images/bus.png" alt="The power of a bus over twelve minutes, measured and estimated"></a><br>
<b><a href="https://github.com/piotr-druzdzel/Semi-Supervised-Regression-with-Bus-Data">Four days with a meter are enough</a></b><br>
A physical model with a learned correction then estimates the energy of any other day of a trolley bus with an error of 5.6%.
</td>
<td width="33%" valign="top">
<a href="https://github.com/piotr-druzdzel/Retrieval-Based-Chat-Bot"><img src="images/chat.png" alt="A chat in Polish with an approved answer and its legal basis"></a><br>
<b><a href="https://github.com/piotr-druzdzel/Retrieval-Based-Chat-Bot">A chatbot that can say “I don’t know”</a></b><br>
It answers HR questions in Polish from an approved base. 4% of its direct answers are wrong; without the right to pass it would be 44%.
</td>
<td width="33%" valign="top">
<a href="https://github.com/piotr-druzdzel/Graphs-for-Household-Devices"><img src="images/graphs.png" alt="Two graphs: one day of shared addresses, and the households found in four weeks"></a><br>
<b><a href="https://github.com/piotr-druzdzel/Graphs-for-Household-Devices">Which devices live in the same home?</a></b><br>
A graph of cookies and addresses from a simulated town, where the truth is known: 95% of the links it makes are right.
</td>
</tr>
</table>

## More projects

**Data engineering**

- [My winter in music](https://github.com/piotr-druzdzel/Spotify-Data-Engineering-and-Analysis): an hourly pipeline for my listening history, with a DuckDB warehouse and 13 quality checks
- [The largest banks, 2012 to 2025](https://github.com/piotr-druzdzel/IBM-Data-Engineering-Certificate-ETL): from pinned Wikipedia revisions and ECB rates to SQL

**Machine learning**

- [House prices in King County](https://github.com/piotr-druzdzel/Deep-Learning-ANN-Regression-House-Prices): a small neural network against gradient boosting, tested on the months that follow
- [Breast cancer diagnosis](https://github.com/piotr-druzdzel/Deep-Learning-ANN-Classification): a neural network against simple models, cross-validated ten times over
- [Early warning of a pump failure](https://github.com/piotr-druzdzel/LSTM-for-Time-Series-Sensor-Data): an LSTM, gradient boosting and a simple rule, judged by lead time and false alarms
- [Airfoil noise](https://github.com/piotr-druzdzel/Regression-NASA-Airfoil-Noise): gradient boosting against the NASA model of 1989
- [What a hot day costs a power plant](https://github.com/piotr-druzdzel/Regression-Combined-Cycle-Powerplant): regression on 9,527 hours, tested on unseen days
- [Explaining a model with SHAP](https://github.com/piotr-druzdzel/Explainable-AI-with-SHAP-values): what it learned about house prices, and how far the explanation can be trusted
- [Eleven ways to select features](https://github.com/piotr-druzdzel/Feature-Selection-Methods): tested where the right answer is known
- [Can you trust a leaderboard?](https://github.com/piotr-druzdzel/LazyPredict-Evaluation): LazyPredict put to the test with duplicates and lucky splits
- [Who earns more than $50K?](https://github.com/piotr-druzdzel/Classification-Salaries-Adult): ranking, threshold, calibration and errors by group
- [Are the clusters real?](https://github.com/piotr-druzdzel/Clustering-Absenteeism): three years of absences, tested against data without groups
- [How to fill in missing values](https://github.com/piotr-druzdzel/Horse-Colic-KNN-Imputation): KNN and chained imputation on veterinary records

**Data analysis**

- [Which customers bring the money?](https://github.com/piotr-druzdzel/RFM-Marketing-Analysis): RFM segments, cohorts and revenue of an online shop
- [Twenty years of US industries](https://github.com/piotr-druzdzel/Data-Analysis-Stock-Prices): growth, four bear markets, and why spreading helps least in a crash
- [663,522 emergency calls](https://github.com/piotr-druzdzel/Data-Analysis-911-Calls): the rhythm of a week, storms, the clock change and the spring of 2020
- [The central limit theorem with dice](https://github.com/piotr-druzdzel/Central-Limit-Theorem): how fast the bell curve appears, and when the rule of 30 fails

**Small exercises**

[genetic algorithm](https://github.com/piotr-druzdzel/Genetic-Algorithm) · [falling blocks](https://github.com/piotr-druzdzel/Falling-Blocks-PyGame) · [handwritten digits](https://github.com/piotr-druzdzel/Deep-Learning-CNN-MNIST) · [stacking](https://github.com/piotr-druzdzel/Stacking-Classification) · [web scraping](https://github.com/piotr-druzdzel/Web-Scraping-Beautiful-Soup-4) · [one-class SVM](https://github.com/piotr-druzdzel/One-Class-SVM) · [isolation forest](https://github.com/piotr-druzdzel/One-Class-Isolation-Forest) · [hill climbing](https://github.com/piotr-druzdzel/Hill-Climbing-Algorithm) · [data cleaning](https://github.com/piotr-druzdzel/Data-Cleaning-Oil-Spill) · [power transformations](https://github.com/piotr-druzdzel/Power-Transformations-Testing)
