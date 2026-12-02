# Campus Lost & Found Management System

**Course:** 2026CSAE100 – Computational Thinking and Programming  
**Language:** Python 3  
**Interface:** Command-line / menu-driven  
**Storage:** CSV files (no external packages required)

## Features
1. Report lost items.
2. Report found items.
3. View lost and found records.
4. Search by item name, category, description or location.
5. Find possible lost/found matches using a transparent score.
6. Update report status (OPEN, MATCHED, CLAIMED, RESOLVED).
7. View data summaries by status and category.

## Matching rule
- Same category: +40
- Same location: +30
- At least one common meaningful description keyword: +30
- Score >= 60: display as **POSSIBLE MATCH**

A possible match is only a candidate. Verify ownership before returning an item.

## Folder structure
```text
Campus_Lost_and_Found_Project/
├── main.py
├── README.md
├── requirements.txt
├── data/
│   ├── lost_items.csv
│   └── found_items.csv
└── tests/
    └── test_matching.py
```

## How to run
1. Install Python 3.10 or later.
2. Extract the ZIP file.
3. Open a terminal in the extracted project folder.
4. Run:

   `python main.py`

The `data` folder and CSV headers are created automatically if they do not exist.

## Suggested demonstration
1. Select **1** and report a lost wallet:
   - Name: Black Wallet
   - Category: Wallet
   - Description: Black leather wallet with student ID
   - Location: Library
   - Contact: Use a demonstration contact value, not a real personal number in screenshots.
2. Select **2** and report a found wallet:
   - Name: Black Leather Wallet
   - Category: Wallet
   - Description: Black leather wallet found near the library
   - Location: Library
   - Contact: Use a demonstration contact value.
3. Select **6**. The pair should score 100/100 and appear as a possible match.
4. Select **5** and search for `wallet`.
5. Select **8** to view the data summary.
6. Select **9** to exit.

## CSV fields
`id, item_name, category, description, location, date, contact, status`

## Testing
Run the matching-function unit tests from the project folder:

`python -m unittest discover -s tests -v`


