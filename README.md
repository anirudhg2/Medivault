# MediVault

A Python application for managing a medicine database and calculating BMI-based dosage recommendations.

## Features
- **Medicine database**: stores medicines with their usage and standard dosage details.
- **Search and lookup**: find a medicine by name and view its information.
- **BMI calculation**: computes a patient's Body Mass Index from height and weight.
- **BMI-based dosage**: adjusts the recommended dosage based on the patient's BMI category.
- **Input validation**: rejects invalid or out-of-range values for height, weight and medicine names.

## How it works
1. The user enters the patient's height and weight.
2. MediVault calculates the BMI:

   ```
   BMI = weight (kg) / (height (m))²
   ```

3. The patient is placed in a BMI category:

   | BMI | Category |
   |---|---|
   | Below 18.5 | Underweight |
   | 18.5 – 24.9 | Normal |
   | 25.0 – 29.9 | Overweight |
   | 30.0 and above | Obese |

4. The user selects a medicine, and MediVault shows its details along with a dosage adjusted for the patient's BMI category.

## Getting started

### Requirements
- Python 3.8 or later

### Run
```bash
git clone https://github.com/anirudhg2/Medivault.git
cd Medivault
python main.py
```

## Project structure
```
Medivault/
├── main.py        # entry point and menu
└── README.md
```

## Future improvements
- Store medicines in a SQL database instead of in-program data
- Add a graphical or web interface
- Support age- and condition-based dosage rules

## Disclaimer
MediVault is an educational project. Its dosage suggestions are simplified and are **not medical advice**. Always follow a doctor's or pharmacist's instructions.
