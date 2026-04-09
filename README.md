Airport Departure Analyser
A Python-based flight data analysis tool built as a university coursework project. It loads airport departure CSV files, computes key statistics, saves results, and renders an interactive histogram of hourly departures per airline.
Features

Input validation for airport codes (IATA 3-letter) and years (2000–2025)
Loads and parses structured CSV flight data
Calculates 10 statistical outcomes including delay rates, airline frequencies, temperature-based filtering, and least common destinations
Saves results to results.txt in append mode so previous runs are preserved
Displays a scaled horizontal histogram using graphics.py for any selected airline
Loops to allow analysis of multiple airports in a single session

Airports Supported
LHR, MAD, CDG, IST, AMS, LIS, FRA, FCO, MUC, BCN
Airlines Supported
BA, AF, AY, KL, SK, TP, TK, W6, U2, FR, A3, SN, EK, QR, IB, LH
Requirements

Python 3.x
graphics.py (John Zelle's graphics library — place in the same directory)
CSV data files named in the format AAAYYYY.csv (e.g. LHR2023.csv)

How to Run
bashpython code.py
Then follow the prompts to enter an airport code and year.
Project Structure
airport-departure-analyser/
├── code.py          # Main application
├── results.txt      # Auto-generated results output (append mode)
├── graphics.py      # Required graphics library
└── *.csv            # Airport data files (e.g. LHR2023.csv)
Author
Subina Upreti — Student ID: w2148855
BSc (Hons) Computer Science, Westminster College
November 2025
