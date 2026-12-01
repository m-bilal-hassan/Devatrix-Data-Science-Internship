DEVATRIX TECHNOLOGIES
Virtual Academy · 6-Week Practical Internship Program
Week 1: Problem Framing and Data Quality
1. Prediction Question
Will a student get placed or not?
2. Target Variable
placement_status (Placed / Not Placed)
3. Dataset
Student Placement Dataset
The dataset contains the following 8 columns:
4. Features
* study_hours (Daily Study Hours)
* attendance (Attendance Percentage)
* sleep_hours (Daily Sleep Hours)
* internet_usage (Internet Usage Hours)
* assignments_completed (Number of Completed Assignments)
* previous_score (Previous Academic Score)
* exam_score (Exam Score)
Target:
- placement_status (Placement Status: Placed / Not Placed)
5. Data Quality
* Missing Values: No missing values.
* Duplicates: No Duplicates.
* Target Distribution: placement-status placed=8356 Not placed=1644
Class Imbalance: The target classes are highly imbalanced because 83.56% of students are Placed, while only 16.44% are Not Placed. The Placed class has significantly more records than the Not Placed class.
Recommendation: Use stratified train-test splitting and consider class balancing techniques such as SMOTE or class weights during model training.
6. Leakage Risks
* exam_score: If we want to predict placement before the final exam, using exam_score could cause data leakage because the result may not be available at prediction time.
* placement_status: This is the target variable, so it must not be included in the input features.
* Other Features: The remaining features can be used for prediction if they are available at the time of prediction.
7. Assumptions
* study_hours represents the number of hours students spend studying daily.
* attendance represents students' attendance percentage.
* sleep_hours represents students' daily sleeping hours.
* internet_usage represents students' internet usage hours.
* assignments_completed represents the number of completed assignments.
* previous_score represents students' previous academic performance.
* exam_score represents students' examination performance.
* placement_status contains two categories: Placed and Not Placed.
