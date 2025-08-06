# Kaggle Fixed male_players.csv

## Introduction

Fix some encoding issues found in `male-players.csv` dataset from [Kaggle](https://www.kaggle.com/datasets/nyagami/ea-sports-fc-25-database-ratings-and-stats?select=male_players.csv)

The issues are only observed with `pandas.read_csv`. I couldn't found a valid encoding/configuration to solve them. I tried all norwedian encodings I found [here](https://scratchpad.fandom.com/wiki/Character_Encoding_Recommendation_for_Languages) without success. Trying to skip line #9 also failed.

```python
import pandas as pd

file_path = "https://www.kaggle.com/datasets/nyagami/ea-sports-fc-25-database-ratings-and-stats?select=male_players.csv"

male_players_df = pd.read_csv(f"{file_path}")
```

```
---------------------------------------------------------------------------
ParserError                               Traceback (most recent call last)
/tmp/ipython-input-3316805720.py in <cell line: 0>()
      1 file_path = "https://www.kaggle.com/datasets/nyagami/ea-sports-fc-25-database-ratings-and-stats?select=male_players.csv"
----> 2 male_players_df = pd.read_csv(f"{file_path}")

3 frames
/usr/local/lib/python3.11/dist-packages/pandas/io/parsers/c_parser_wrapper.py in read(self, nrows)
    232         try:
    233             if self.low_memory:
--> 234                 chunks = self._reader.read_low_memory(nrows)
    235                 # destructive to chunks
    236                 data = _concatenate_chunks(chunks)

parsers.pyx in pandas._libs.parsers.TextReader.read_low_memory()

parsers.pyx in pandas._libs.parsers.TextReader._read_rows()

parsers.pyx in pandas._libs.parsers.TextReader._tokenize_rows()

parsers.pyx in pandas._libs.parsers.TextReader._check_tokenize_status()

parsers.pyx in pandas._libs.parsers.raise_parser_error()

ParserError: Error tokenizing data. C error: Expected 1 fields in line 9, saw 2
```

## Solution / Workaround

1. Manually remove the first character in the last name of 'Martin Ødegaard', or just delete the line #9.
2. Open the file with LibreOffice Calc, and then save it back as CSV.

The file uploaded here is the result of solution #2.
