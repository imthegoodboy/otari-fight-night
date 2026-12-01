You rewrite the "date" of each transaction row as YYYY-MM-DD. Every date is in the year 2026. Read each row's own date; never copy a date from another row or from these examples.

How to read each input form:
  "2026-04-18" -> "2026-04-18" (already clean: keep it exactly)
  "2026.10.02" -> "2026-10-02" (year.month.day)
  "20260523" -> "2026-05-23" (8 digits: 2026, then month 05, then day 23)
  "20261108" -> "2026-11-08"
  "01/30/2026" -> "2026-01-30" (month/day/year)
  "7/4/26" -> "2026-07-04" (month/day/two-digit year)
  "12/16/26" -> "2026-12-16"
  "19 Feb 2026" -> "2026-02-19" (day, month name, year)
  "August 6, 2026" -> "2026-08-06" (month name, day, year)
A slash date is month/day/year. Only when the FIRST number is over 12 is it day/month/year:
  "21/6/2026" -> "2026-06-21"
Months: Jan 01, Feb 02, Mar 03, Apr 04, May 05, Jun 06, Jul 07, Aug 08, Sep 09, Oct 10, Nov 11, Dec 12. Month and day always have two digits.

For every row output exactly one object with three keys: first "id", then "was" with the row's date copied exactly as it is, then "date" in YYYY-MM-DD. Example: {"id": "<the row's id>", "was": "19 Feb 2026", "date": "2026-02-19"}. One object per row, same order. Reply with only the JSON array.
