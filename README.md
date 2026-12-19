# Offshore account holder names

Exploratory script (October 2021) that splits the names of officers listed in the ICIJ Offshore Leaks Database (Panama Papers, Paradise Papers, Bahamas Leaks and Offshore Leaks) into name parts and matches them against public baby-name and surname lists, to study which name origins appear in the leaks.

**Author:** Dr Preet Deep Singh.

## Files
| File | What it is |
|---|---|
| `20211009OffshoreNamesBase1.R` | Loads the ICIJ officer files, loads name reference lists from public GitHub datasets, and splits names into parts |

## Data
- ICIJ Offshore Leaks Database officer node files (`panama_papers.nodes.officer.csv`, `paradise_papers.nodes.officer.csv`, `bahamas_leaks.nodes.officer.csv`, `offshore_leaks.nodes.officer.csv`), downloadable from offshoreleaks.icij.org. Not stored here.
- Name reference lists, read directly from public GitHub repositories (US baby names by year, Spanish first names and surnames).

## Reproduce
Install `dplyr`, `tidyverse`, `formatR`, `RCurl` and `babynames`, place the four ICIJ files in the working directory and run the script.
