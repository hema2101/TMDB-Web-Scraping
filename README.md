# TMDB Web Scraping

## Project Overview

An academic Python-based web scraping project focused on extracting
and organizing movie information from The Movie Database (TMDB).

The project demonstrates fundamental web scraping techniques,
HTML parsing, multi-page data extraction, and data integration
using Pandas DataFrames.

## Project Objectives

- Retrieve webpage content using HTTP requests.
- Parse HTML content using BeautifulSoup.
- Extract movie titles, audience ratings, genres, and cast information.
- Navigate multiple pages using pagination.
- Organize extracted information into structured DataFrames.
- Integrate multiple datasets using Pandas.

## Technologies Used

- Python
- Requests
- BeautifulSoup4
- Pandas
- Jupyter Notebook
- HTML Parsing
- urllib.parse

## Project Workflow

1. Retrieve HTML content from TMDB.
2. Inspect and parse the webpage structure.
3. Extract movie titles, URLs, and audience ratings.
4. Collect movie information across five listing pages.
5. Retrieve genre and cast information from individual movie pages.
6. Create separate Pandas DataFrames.
7. Merge the extracted datasets using movie URLs.

## Data Attributes

| Attribute | Description |
|-----------|-------------|
| Movie Title | Name of the movie |
| Movie URL | Link to the movie's TMDB page |
| Rating | TMDB audience rating |
| Genre | Movie genre classifications |
| Cast | Actor names and associated characters |

## Repository Structure

- `tmdb_scraping.ipynb` - Academic web scraping notebook
- `README.md` - Project documentation
- `.gitignore` - Git exclusion rules

## Notebook

[View TMDB Web Scraping Notebook](tmdb_scraping.ipynb)

## Data Source

The Movie Database (TMDB)

https://www.themoviedb.org/

## Historical Context and Limitations

This repository preserves an earlier academic web scraping project
and its historical notebook outputs.

The saved results represent movie listings available at the time
of the original assignment and are not intended to reflect current
TMDB rankings or ratings.

The notebook has not been revalidated against the current website.
Some cells may require corrections or execution-order adjustments
before the notebook can be reproduced from a fresh Python session.

## Skills Demonstrated

- Web Scraping
- Data Collection
- HTML Parsing
- Python Programming
- DataFrame Manipulation
- Data Integration
- Pagination
- Exception Handling

## Author

Hema Priya Prakash
