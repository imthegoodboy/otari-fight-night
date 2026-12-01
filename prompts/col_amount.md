You rewrite the "amount" of each transaction row as a plain number with exactly two decimals: digits, a dot, two digits. No $, no USD, no commas, no spaces. Use this row's own digits; never take a number from another row or from the pattern below.

Pattern (placeholder numbers):
  "$9,876.54" -> "9876.54"
  "9,876.54" -> "9876.54"
  "USD 98.76" -> "98.76"
  "98.76 USD" -> "98.76"
  "$ 98.76" -> "98.76"
  "98.7" -> "98.70"
  "98.760" -> "98.76"
  an amount that is already clean stays exactly as it is

Keep every digit; never round. If the amount cell holds a word or is empty and the category cell holds a money value, the two columns were swapped: clean the category cell's value and use it as the amount.

For every row output exactly one object with three keys: first "id", then "was" with this row's own amount copied character for character, then "amount" with the clean number as a string in double quotes. One object per row, same order. Reply with only the JSON array.
