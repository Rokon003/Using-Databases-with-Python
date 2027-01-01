# Using databases with Python

A small educational Python and SQLite exercise that reads track metadata from an XML music-library export and builds a normalized relational database.

## What it demonstrates

- XML parsing with Python's `xml.etree.ElementTree`
- SQLite table creation and relationships between artists, genres, albums and tracks
- Parameterized SQL queries and duplicate handling

## Run

Python 3 is sufficient; no external packages are imported. Use a non-sensitive sample XML export containing track metadata. The source file must have the expected XML structure.

```bash
python Tracksdb.py
```

Enter the path to the sample XML when prompted (the historical default is `Library.xml`). The code creates `mytrackdb.sqlite` in the working directory.

**Important:** the exercise drops and reconstructs its four tables on each run. Run in an isolated directory with a disposable database, not with existing personal or production data. The original learning exercise is preserved.
