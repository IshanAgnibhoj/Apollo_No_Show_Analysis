# Apollo Hospitals – Appointment No-Show Analysis

## About the Project

In this project, I analyzed Apollo Hospitals appointment data from 2022 to 2024 using Python.

The main goal was to understand patient appointment patterns, explore why some patients miss their appointments, and study how reminders, patient behaviour, and appointment scheduling relate to no-shows.

I also explored revenue metrics, doctor utilization, and patient waiting times to understand different aspects of hospital operations.

## Project Objectives

- Analyze appointment trends and overall no-show rate.
- Identify specialties and cities with higher no-show rates.
- Study the relationship between booking lead time and missed appointments.
- Compare different patient reminder methods.
- Explore patient demographics and repeat-visit patterns.
- Analyze revenue and doctor utilization.
- Suggest improvements based on the analysis.

## Dataset

The project uses two datasets:

| Dataset | Records | Description |
|---|---:|---|
| Appointments | 75,000 | Appointment and patient-related information |
| Doctors | 320 | Doctor details and specialties |

## Tools Used

- Python
- Pandas
- Matplotlib
- Google Colab

## Analysis Covered

**1. Business Overview**
- Monthly and quarterly appointment trends.
- Appointment status and booking channel distribution.

**2. No-Show Analysis**
- No-show rates by specialty and city.
- Booking lead time.
- Appointment timing, weekdays and weekends.
- Appointment type and booking channel.

**3. Patient Engagement**
- Comparison of reminder methods.
- Membership and repeat-visit analysis.
- Previous no-show patterns.

**4. Patient Segmentation**
- Age-group analysis.
- Gender and chronic condition.
- Visit reasons.
- Age distribution across selected specialties.

**5. Financial Performance**
- Revenue from completed appointments.
- Estimated potential fees associated with no-shows.
- Revenue by specialty and city.
- Payment mode and insurance analysis.

**6. Doctor Utilization & Service Quality**
- Doctor utilization by specialty.
- Patient waiting time.
- Consultation duration and satisfaction.
- Doctor experience and consultation fees.

## Key Findings

The analysis showed differences in no-show patterns across specialties, cities, booking lead times, and reminder methods.

It also highlighted patterns in patient engagement, revenue metrics, and doctor utilization.

For detailed findings, charts, and supporting analysis, please refer to the Project File `Apollo_No_Show_Analysis_Project.ipynb`.

## Business Recommendations

Based on the analysis, I suggest:

- Strengthening patient reminder communication.
- Giving more attention to specialties with higher no-show rates.
- Monitoring appointments booked well in advance.
- Following up with patients who have missed previous appointments.
- Improving revenue reporting and monitoring.
- Regularly tracking doctor utilization and patient waiting times.

## Important Business Rules

- No-show rate = No-Show appointments / (Completed + No-Show + Cancelled appointments).
- Scheduled appointments are excluded from the no-show rate calculation.
- Revenue and quality metrics are analyzed only for Completed appointments.
- `None` in chronic condition, membership type, insurance provider, and cancellation reason means the field is not applicable.
- Fees associated with no-show appointments are estimates, not confirmed revenue losses.

## Project Files

- `Apollo_No_Show_Analysis_Project.ipynb` – Complete Python analysis, visualizations, and findings.
- `README.md` – Project overview and documentation.

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Make both CSV datasets available in the notebook's working directory.
4. Open the notebook in Google Colab or Jupyter Notebook.
5. Run the cells in sequence.

## What I Learned

This project gave me practical experience working with a large dataset, performing data quality checks, using Pandas for analysis, creating visualizations, and connecting data findings with business problems.

It also helped me understand the importance of checking business rules and interpreting results carefully before making recommendations.

---

**Project:** Milestone Project 4  
**Author:** Ishan
