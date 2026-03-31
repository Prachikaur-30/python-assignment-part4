# Part 4: Data Visualization & Machine Learning

## Assignment Overview
A complete **Student Performance Analysis & Prediction** pipeline that explores a student dataset, produces meaningful visualizations using Matplotlib and Seaborn, and builds a Logistic Regression model to predict whether a student will pass or fail.

## Concepts Covered
1. **Data Exploration with Pandas** — Loading CSV, inspecting shape/dtypes, summary statistics, group-wise averages
2. **Matplotlib Visualizations** — Bar chart, histogram, scatter plot, box plot, and line plot
3. **Seaborn Visualizations** — Grouped bar plots with subplots, scatter plot with regression lines
4. **Machine Learning with scikit-learn** — Train/test split, feature scaling, Logistic Regression, evaluation, feature importance
5. **Bonus** — Prediction for a new student with probability scores

## File Structure
```
├── part4_visualization_ml.ipynb   # Jupyter notebook with all tasks
├── students.csv                   # Dataset (15 students)
├── plot1_bar.png                  # Average score per subject
├── plot2_hist.png                 # Math score distribution
├── plot3_scatter.png              # Study hours vs average score
├── plot4_box.png                  # Attendance distribution (Pass vs Fail)
├── plot5_line.png                 # Math & Science scores by student
├── plot6_seaborn_bar.png          # Seaborn bar plot (Math & Science by Pass/Fail)
├── plot7_seaborn_scatter.png      # Seaborn scatter with regression lines
└── README.md                     # This file
```

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook part4_visualization_ml.ipynb
```

## Requirements
- Python 3.6+
- pandas, numpy, matplotlib, seaborn, scikit-learn
- Jupyter Notebook

## Plot Descriptions

### Plot 1 — Bar Chart: Average Score per Subject
![plot1_bar](plot1_bar.png)

Bar chart showing the average score across all 15 students for each subject (math, science, english, history, pe). PE has the highest average, history the lowest.

### Plot 2 — Histogram: Math Score Distribution
![plot2_hist](plot2_hist.png)

Histogram with 5 bins showing the distribution of math scores. A vertical dashed red line marks the mean (65.00).

### Plot 3 — Scatter Plot: Study Hours vs Average Score
![plot3_scatter](plot3_scatter.png)

Scatter plot with study hours per day on the x-axis and average score on the y-axis. Green dots represent students who passed, red dots represent those who failed. A clear positive correlation is visible.

### Plot 4 — Box Plot: Attendance (Pass vs Fail)
![plot4_box](plot4_box.png)

Side-by-side box plots comparing attendance percentage distributions for passing and failing students. Passing students have significantly higher attendance (median ~85%) compared to failing students (median ~61%).

### Plot 5 — Line Plot: Math & Science Scores by Student
![plot5_line](plot5_line.png)

Line plot with student names on the x-axis and scores on the y-axis. Math (solid line with circles) and Science (dashed line with squares) are plotted for each student, showing the two subjects track closely.

### Plot 6 — Seaborn Bar Plot: Math & Science by Pass/Fail
![plot6_seaborn_bar](plot6_seaborn_bar.png)

Two side-by-side Seaborn bar plots using subplots. Left: average math score split by pass/fail. Right: average science score split by pass/fail. Both subjects show a large gap between passing and failing students.

### Plot 7 — Seaborn Scatter with Regression Lines
![plot7_seaborn_scatter](plot7_seaborn_scatter.png)

Seaborn scatter plot of attendance vs average score, coloured by pass/fail. Separate regression lines (with confidence intervals) are drawn for each group, both showing strong positive trends.

## Execution Output

```
=== Task 1: Data Exploration with Pandas ===

1) First 5 rows:
      name  math  science  english  history  pe  attendance_pct  \
0    Alice    88       92       76       80  95              92
1      Bob    42       55       48       50  60              65
2  Charlie    75       70       80       68  88              85
3    Diana    95       98       91       89  97              98
4      Eve    38       42       50       45  55              58

   study_hours_per_day  passed
0                  4.5       1
1                  1.2       0
2                  3.0       1
3                  6.0       1
4                  0.8       0

2) Shape (rows, columns):
(15, 9)

3) Data types:
name                    object
math                     int64
science                  int64
english                  int64
history                  int64
pe                       int64
attendance_pct           int64
study_hours_per_day    float64
passed                   int64

4) Summary statistics for numeric columns:
(describe() output with mean, std, min, 25%, 50%, 75%, max for all numeric columns)

5) Passed vs Failed counts:
1    9
0    6

6) Average subject scores for students who passed:
math       77.555556
science    76.555556
english    77.222222
history    72.111111
pe         86.000000

7) Average subject scores for students who failed:
math       43.500000
science    49.333333
english    46.833333
history    48.333333
pe         58.000000

8) Student with highest overall average:
Diana with average score 94.00

=== Task 2: Matplotlib Visualizations ===
(5 plots generated and saved as .png files)

=== Task 3: Seaborn Visualizations ===
(2 plots generated and saved as .png files)

=== Task 4: Machine Learning (Logistic Regression) ===
Training Accuracy: 1.0000
Test Accuracy: 1.0000

Per-student test predictions:
Jack: actual=0, predicted=0 -> ✅ correct
Liam: actual=0, predicted=0 -> ✅ correct
Alice: actual=1, predicted=1 -> ✅ correct

Feature coefficients sorted by absolute value:
english: 0.8125
attendance_pct: 0.5219
study_hours_per_day: 0.4844
pe: 0.4750
math: 0.4379
science: 0.3230
history: 0.2629

=== Task 5: Bonus Prediction ===
Prediction for new student: Pass (1)
Probability -> Fail: 0.0920, Pass: 0.9080
```

## Seaborn vs Matplotlib Comparison
Seaborn made grouped comparisons and trend overlays faster because many defaults are cleaner for statistical plots. Matplotlib took a bit more manual setup but gave tighter control over styling details, exact colors, and plot elements. In short: Seaborn is quicker for high-level analysis visuals, while Matplotlib is better for fine-grained customization.