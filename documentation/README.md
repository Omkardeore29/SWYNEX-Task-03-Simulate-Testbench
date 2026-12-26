# SWYNEX VLSI Design Internship – Task 03

## Project Title
Simulate Testbench

## 1. Objective
To simulate the digital controller testbench and compare expected outputs with observed outputs.

## 2. Tools Used
- EDA Playground
- Icarus Verilog
- Python
- Visual Studio Code

## 3. Input Data
- practice-data.csv
- data-dictionary.csv

The supplied practice dataset contains 16 synthetic records.

## 4. Verilog Implementation
The digital controller uses the Boolean expression:

Y = (~reset) & enable & input_a & input_b

## 5. Testbench Simulation
All 16 input combinations were simulated.

Result: 16/16 test cases passed.

## 6. Validation Results

| Test | Result |
|---|---|
| Normal input | PASS |
| Missing input | PASS |
| Constraint violation | PASS |

## 7. Evidence
Screenshots of simulation and validation results are stored in the evidence folder.

## 8. Conclusion
The digital controller testbench was successfully simulated. All 16 practice cases matched their expected outputs, and the missing-input and constraint-violation checks passed.

## 9. Limitations
The supplied practice data is synthetic. Simulation verifies the specified digital logic and does not represent physical hardware testing.
