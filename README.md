# Data-File-Parser-CLI
Python Project to read , validate and process KL3 export files and generate good and broken records as CSV files.
Task 2: Data File Parser Package and CLI

Project Overview

This project uses Python to read and validate KL3 export files. It processes multiple files, identifies valid and invalid records, and saves the results into separate CSV files.

Technologies Used

- Python
- Google Colab
- Pandas
- CSV File Handling

Project Work

- Read and processed 32 KL3 export files.
- Split each record into individual fields.
- Checked records using validation rules.
- Identified invalid records and recorded their rejection reasons.
- Generated separate CSV files for valid and rejected records.

Results

- Files processed: 32
- Accepted records: 1,738
- Rejected records: 61

Output Files

1. "good_lines.csv" – Contains accepted records.
2. "broken_lines.csv" – Contains rejected records with reasons.

Google Colab Notebook

"Click here to open the Google Colab Notebook" (https://colab.research.google.com/drive/1uqBIV1Pgyfcd14UKzCPqjTbnLVcny4Ri?usp=sharing)

How to Run

1. Open the Google Colab notebook using the link above.
2. Upload or extract the provided project files.
3. Run the notebook cells in order.
4. The program generates "good_lines.csv" and "broken_lines.csv".

Author 
Budida Siri
