## Why I built this?

Companies are using more and more AI tools, and each one can go wrong, for example a chatbot giving wrong answers or a CV tool rejecting applicants unfairly. 

A risk reigster helps a company see which AI risks ar ehte most serious so they can fix those first. 

## What it does?
It helps in identifying risks with there scoring levels
Counts how many are high, medium and low risks

It lists the high risk system
It lets you add a new system as well
Saves every risk to jason file 

## How to run it?
python3 riskregister.py 

## Example
------- AI Risk Register -------

customer_chatbot | customer_service  | Score:  12
cv_screening_tool | hr  | Score:  15
recruitment_chatbot | hr  | Score:  16
AI_priceseter | pricing_team   | Score:  6

Summary:  {'high': 2, 'medium': 1, 'low': 1}
['cv_screening_tool', 'recruitment_chatbot']


## What I learned
Building functions 
Using loops
Using if,elif and else statements
Using jason 
Using lists and dictionaires 
Used matplotlib
