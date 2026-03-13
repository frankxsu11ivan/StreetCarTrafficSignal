# StreetCarTrafficSignal
Signals 
import re
from PyPDF2 import PdfReader
import pandas as pd
from collections import Counter
# adding PDF map and stripping information
csv_path = '/mnt/data/traffic_signal_locations_from_pdf.csv'
df = pd.read_csv(csv_path)
# Clean newlines and excess spaces
if 'Street & Cross Street' in df.columns:
    df['Street & Cross Street'] = df['Street & Cross Street'].astype(str).str.replace('\n',' ', regex=False).str.replace('  ',' ', regex=False).str.strip()
# Replace '(unspecified)' with blank for cleaner deliverable
for col in ['Traffic Signal Arm Height','Zone','Station Point']:
    if col in df.columns:
        df[col] = df[col].replace({'(unspecified)':''})

# Save cleaned
clean_csv = '/mnt/data/traffic_signal_locations_from_pdf_clean.csv'
df.to_csv(clean_csv, index=False)

clean_csv, df.head(10).to_dict(orient='records'), len(df)
