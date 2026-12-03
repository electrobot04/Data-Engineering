# 1. Unit at a glance

1. What is data cleaning (data cleansing)?

	 Finding and fixing wrong, missing, duplicate or inconsistent values so that analysis and ML models can trust the data.

2. Why does the "good" data is rarely clean?

	Errors enter at every step: app bugs, crashes timing issues, broken sensors and human input. Almost every real dataset has some.

---
# 2. Why data gets dirty, and why it matters

1. Name four causes of dirty data.

	- Unexpected application states
	- Bugs in the logic or in transmission
	- Crashes
	- Timing issues when writing
	- Broken sensors
	- People typing wrong data

2. Why is accepting "a few faulty values" brittle?

	A handful of bad values can move a result a lot: one 208-passengers trip made the mean 15 times too high, and "missing" stored as 0 or -1 gets counted as a real value.

3. What does "garbage in, garbage out" mean for machine learning?

	 A model learns only from its data, so poor training data gives a poor model, however advanced the algorithm.

---
# 3. Types of dirty data

1. What is the difference between an exact duplicate and a near-duplicate?

	An duplicate repeats every value. A near-duplicate is the same real thing with small difference (case, spaces, format), like "Anna Mueller" and "anna mueller"; it needs normalizing or fuzzy matching to find.

2. What is a sentinel value, and why is it dangerous?

	A fake value such as 0, -1 or 9999 that means "missing" or "unknown". Software treats it as a real number, so averages and models come out wrong.

3. Give an example of a rule (constraint) violation.

	Two fields must agree do not: ZIP code 10115 with the city Hamburg, or an end date before the start date.

---
# 4. Data Quality: dimensions and metric you can test

1. Name six data quality dimensions.

	Completeness, uniqueness, validity, consistency, accuracy, timeliness.

2. What is the difference between validity and accuracy?

	Validity: the value follows the rules (type, range, format).
	Accuracy: the value matches reality. An age of 35 is valid, but inaccurate if the person is really 53.

3. Why write data quality checks as tests?

	Tests run automatically on every batch and stop the pipeline when data breaks a rule, like unit tests in software. They also catch problems the cleaning code missed.

---
# 5. The data cleaning pipeline, and ETL vs ELT naming?

1. What are the five stages of a cleaning pipeline?

	Profile, detect, repair, validate, monitor. If validation fails, go back to detect.

2. What is the difference between ETL and ELT?

	ETL transforms (cleans) the data before loading it into the warehouse. ELT loads the raw data first and transforms it inside the warehouse or data lake, so the raw copy is kept.

3. What is reverse ETL?

	Sending clean or derived data from the warehouse back into the tools people use, for example a churn-risk score into the sales team's CRM.

---
# 6. Hands-on: cleaning data in Python with pandas

1. Why should a cleaning pipeline never change the raw data in place?

	So mistakes can be undone and steps re-run. The raw data stays the source of truth; cleaned data goes to a new file or table.

2. When is the median better than the mean for filling missing values?

	When the column has outliers or is skewed: the median is not pulled by extreme values.

3. Why add an "is_missing" flag column?

	Missingness itself can carry information (for example, high earners skip the income question), and the flag lets the analysis or model use it.

---
# 7. Outlier detection and correction

1. What is the difference between an error outlier and a real outlier?

	An error outlier is impossible or a mistake (age 210). A real outlier is rare but genuine (a billionar's income). In fraud detection the outlier is exactly what you want to find, so never delete it blindly.

2. What is the masking effect of the z-score?

	The outlier itself inflates the mean and standard deviation, which shrinks every z-score, so other outliers can go undetected.

3. Why are the IQR rule and MAD called robust?

	They use quartiles and medians, which barely move when a few extreme values are added.

---
# 8. Type inference

1. What is type inference?

	Automatically guessing each column's type (boolean, integer, float, date, text) from its values, as tools do when reading a CSV file.

2. What is the difference between a syntactic and a semantic type?

	Syntactic: what the value looks like (01067 look like an integer). 
	Semantic: what it means (a ZIP code, an identifier, so it must stay text). 

3. How does majority-vote type inference also find errors?

	It picks the type that most values (above a threshold) can be read as; the values that do not fit that type are reported as likely dirty data.

---

# 9. Paper: "Data cleaning is a machine learning problem that needs data systems help"

1. Why does Ilyas say fixing error types one at a time fails?

	Error types appear together and interact (finding duplicates first needs schema mapping, imputation and outlier removal). There is no correct order, and running separate tools one after another still gives poor precision and recall.

2. How does HoloClean see a table?

	Every cell is a random variable. Rules, dictionaries, reference data and the data's own statistics feed one probabilistic model that predicts the most likely value of each cell.

3. What is blocking in deduplication, and why is it needed?

	Comparing only records that share a key (such as the same ZIP code). Without it, every pair must be compared: 1 million records means about 500 billion pairs.

---



