# E-Pharmacy Price Comparison System

[![Python](https://img.shields.io/badge/Python-3.11-blue)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit->=1.25-orange)](https://streamlit.io/)
[![Pandas](https://img.shields.io/badge/Pandas->=2.0-blue)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib->=3.7-red)](https://matplotlib.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## Description

Finding the best price for medicines online can be time-consuming. This Python and Streamlit-based tool simplifies it by comparing medicine prices across multiple online pharmacies using the SerpAPI Google Shopping API. It helps users quickly find the lowest price and visualize comparisons through charts.

## Features

* Fetch live medicine prices from multiple pharmacies
* Compare prices and highlight the cheapest option
* Visualize comparisons with bar & pie charts
* Simple and user-friendly Streamlit interface

## How It Works

1. Enter a medicine name and select how many results to compare.
2. The app queries the SerpAPI Google Shopping engine and receives product data.
3. It extracts price, title, source, and buy link for each result.
4. The system identifies the lowest price option and displays it separately.
5. Bar and pie charts are generated for visual comparison.

## Tech Stack

* **Python:** 3.11
* **Streamlit:** >=1.25
* **SerpAPI:** latest
* **Pandas:** >=2.0
* **Matplotlib:** >=3.7

## Requirements

The following key packages are required (included in `requirements.txt`):

* streamlit
* serpapi
* pandas
* matplotlib

**Note:** You will need a **SerpAPI API Key** to run the app. Configure it either as an environment variable or directly inside `app.py`.

```bash
# Example: Set SerpAPI key (Linux/macOS)
export SERPAPI_API_KEY="your_api_key_here"

# Windows (PowerShell)
setx SERPAPI_API_KEY "your_api_key_here"
```

## Installation

```bash
# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt
```

## Usage

```bash
# Run the Streamlit app
streamlit run app.py
```

* Enter a medicine name
* View prices
* Check the best option
* See charts for comparison

## Folder Structure

```
project/
│── app.py
│── requirements.txt
│── README.md
└── images/ (optional)
```

## Contributing

Pull requests are welcome. Please follow clean coding practices and include proper documentation.

## License

MIT License – see LICENSE file for details.
