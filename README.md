# Predicting High-Emission Commodities from Supply Chain Greenhouse Gas Data

Final project for COMP714: Machine Learning, University of the Potomac.
Author: Md Emon Ahmed

## About
This project classifies U.S. commodities as high or low emission per dollar,
using the U.S. EPA Supply Chain Greenhouse Gas Emission Factors v1.3.
Four scikit-learn models are compared. Random forest was the best,
with 87.2% accuracy and an F1 score of 0.875 on the test set.

## Files
- COMP714_Final_Project.ipynb: the notebook with all results
- COMP714_Final_Project.pdf: PDF printout of the notebook
- Two CSV files: the EPA data

## How to run
Keep the CSV files in the same folder as the notebook, then run all cells.
Needs: pandas, numpy, matplotlib, seaborn, scikit-learn
