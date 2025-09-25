# covid-19-data-analysis
Basic data analysis on COVID-19 dataset using pandas and matplotlib
# # COVID-19 Data Analysis

import pandas as pd
import matplotlib.pyplot as plt

# Load the COVID-19 dataset
url = "https://raw.githubusercontent.com/datasets/covid-19/main/data/countries-aggregated.csv"
df = pd.read_csv(url)

# Show the first few rows
df.head()
# Filter data for India
india = df[df["Country"] == "India"]

# Convert 'Date' column to datetime
india["Date"] = pd.to_datetime(india["Date"])

# Plot confirmed cases over time
plt.figure(figsize=(10, 5))
plt.plot(india["Date"], india["Confirmed"], label="Confirmed Cases", color="blue")
plt.title("COVID-19 Confirmed Cases in India")
plt.xlabel("Date")
plt.ylabel("Number of Cases")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
