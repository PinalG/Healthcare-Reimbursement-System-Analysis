# Healthcare-Reimbursement-System-Analysis
This repository contains a comprehensive analysis of healthcare claim data and machine learning models to predict claim acceptance. The dataset includes various claim features, diagnosis codes, treatment codes, patient demographics, and the outcome status

## Dataset Overview

The provided dataset (healthcare_claims.csv) contains information about insurance claims with:

- `claim_id`: Unique identifier for each claim
- `diagnosis_code`: Medical code indicating diagnosis category
- `treatment_code`: Code representing the treatment administered
- `patient_age`: Age of patient in years
- `patient_gender`: Gender encoded as binary (0=Male, 1=Female)
- `claim_amount`: Requested reimbursement amount for the claim
- `accepted`: Claim outcome status (binary: 0=denied, 1=accepted)

## Analysis Summary

Our analysis revealed several key insights:

### Key Findings:
- Female patients have a higher acceptance rate compared to male patients
- Patients with diagnosis code A01 are most commonly associated with accepted claims
- Treatment codes T01 and T02 show consistent patterns across claim outcomes
- Younger patients tend to have higher claim acceptance rates
