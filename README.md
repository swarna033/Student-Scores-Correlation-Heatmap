# Student Scores Correlation Heatmap

## Project Description
This project is based on Fundamental Data Science. It creates a student marks dataset and calculates the correlation between different subjects using Python.

## Dataset Details
- Number of Students: 10
- Number of Subjects: 4
- Subjects: Maths, Science, History, English
- Marks Range: 50 to 99

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn

## Libraries Used
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

## Steps Performed
1. Set random seed.
2. Generate student marks dataset.
3. Create DataFrame.
4. Save dataset as CSV file.
5. Load CSV into NumPy array.
6. Calculate correlation matrix.
7. Visualize correlation using heatmap.

## Output
A correlation matrix and a heatmap displaying the relationship between four subjects with numerical correlation values.

## How to Run
Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn
```

Run the Python program:

```bash
python student_scores.py
```

## Result
Successfully created a student scores dataset and visualized the correlation matrix using a heatmap.
