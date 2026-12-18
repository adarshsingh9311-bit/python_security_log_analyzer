# Python Security Log Analyzer

## Overview
A beginner-level cybersecurity project built using Python and Pandas to analyse login activity records and identify potentially suspicious login behaviour.

## Features
- Creates a sample login activity dataset.
- Analyses login records.
- Counts failed login attempts.
- Groups failed attempts by IP address.
- Flags IP addresses with repeated failed attempts.
- Visualizes login activity using Matplotlib.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab

## Detection Method
Uses a simple rule-based approach to flag IP addresses with three or more failed login attempts.

**Note:** This threshold is for demonstration purposes and does not establish that an IP address is malicious.

## Learning Outcomes
- Practised data analysis using Pandas.
- Learned basic security log analysis.
- Applied filtering and grouping techniques.
- Understood a basic approach to suspicious activity monitoring.

## Future Improvements
- Analyse actual sample log files.
- Add timestamp-based analysis.
- Generate automated security reports.
- Explore machine-learning-based anomaly detection.

## Project Status
Completed — Initial beginner version using synthetic login data.
