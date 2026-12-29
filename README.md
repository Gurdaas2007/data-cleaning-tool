# Data Cleaning Tool

A Python script that cleans student data from CSV or JSON files using pandas.

## Features
- Processes large CSV files in chunks
- Removes missing, invalid and duplicate rows
- Tidies names and adds Pass/Fail results
- Saves the output to `cleaned.csv`

## Installation
```
pip install -r requirements.txt
```

## How to Run
```
python app.py
python app.py yourfile.csv
```
Input files need `name` and `marks` columns.

## Testing
```
python -m unittest
```

## Author
Gurdaas
