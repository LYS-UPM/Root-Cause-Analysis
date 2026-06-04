# Root-Cause-Analysis
When manufacturing discrepancies arise, identifying the true root cause rather than treating surface-level symptoms is paramount. This project demonstrates a systematic, data-driven Root Cause Analysis (RCA) framework targeting high-frequency CNC machining defects, including Burrs, Dimensional Errors, and Deformations.

# Analytical Methodology:

Pareto Analysis (The "Vital Few"): Utilized Python (pandas and matplotlib) to process historical defect logs and construct an automated Pareto chart. The analysis successfully isolated the "Vital Few" (e.g., Burrs accounting for over 45% of total defects), allowing for targeted resource allocation based on the 80/20 rule.

4M1E Fishbone Breakdown: Replaced traditional brainstorming with empirical data to construct a Cause-and-Effect (Fishbone) model. Defect triggers were categorized into the 4M1E framework (Man, Machine, Material, Method, Environment).

# Engineering Diagnosis: 
For instance, the RCA isolated that severe 'Burr' formation was predominantly caused by a combination of Machine variance (accelerated tool wear) and Method flaws (excessive feed rates during finishing cuts).

# Impact:
By transitioning from intuitive guessing to statistical Pareto isolation and 4M1E correlation, this RCA framework provides actionable engineering countermeasures, directly closing the loop in the Quality Control lifecycle.

<img width="950" height="452" alt="Screenshot 2026-06-05 051817" src="https://github.com/user-attachments/assets/3e531bf4-41bf-4ab7-be01-a1b499222e4a" />
