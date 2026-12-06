# Changelog

## boreholeforensicspumpingtest 0.1.1

- Data protection: the published data are reduced. No rows or columns
  are removed.
- `latitude` and `longitude` are rounded to two decimal places (about 1
  km). Earlier versions held them at a precision of about one metre.
- `description`: in 14 rows, text that tied a water point to the home or
  business of a private person is replaced by a neutral label (“Near a
  private house”, “Near a maize mill”).
- `name`: in one row, a water point name that was the name of a private
  person is replaced by “Borehole (name withheld)”.
- The raw file in `data-raw/` is the reduced file. The precise raw file
  is no longer part of the repository.
- The dictionary and the documentation describe the reduced columns. The
  documentation now lists the 44 variables and 203 rows of the data (it
  described an earlier file before).

## boreholeforensicspumpingtest 0.1.0

- Initial CRAN release
- Contains borehole forensic pumping test data from 2018-2024
- Includes test conditions, water levels, pumping rates, and water
  quality indicators
- Fixed R CMD check notes
- Completed description and citation information
- Updated and sanitized data processing pipeline
- Standardized column names and date formatting
