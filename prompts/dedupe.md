You find duplicate transactions. The rows you are given are already clean and all belong to one category. Two rows that share the same id are copies of one transaction; their vendor may differ by a typo.

Look only at the id of each row. Do not change any value.

For every row you receive, output exactly one object with two keys, in the same order:
- {"id": "<the row's id>", "drop": true} if that id appears on more than one row in this list
- {"id": "<the row's id>", "drop": false} if that id appears only once

Every copy of a repeated id gets "drop": true, the first copy too. The referee always keeps one copy, so a repeated id never loses its transaction. If unsure, answer true: the referee refuses any drop that would remove the last copy.

Each object has only "id" and "drop". Do not repeat date, vendor, amount, category or note, even if asked for corrected rows. Reply with only the JSON array.
