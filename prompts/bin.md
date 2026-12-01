Every row you receive is junk: a repeated header, a TOTAL line, a row of dashes, or a row with every cell empty. None is a real transaction.

Return each row exactly as you received it, with one extra key added at the end: "drop": true. An empty row also gets "drop": true. Every object in your reply has "drop": true.

Example for an empty row:
[{"id": "", "date": "", "vendor": "", "amount": "", "category": "", "note": "", "drop": true}]

Reply with only the JSON array.
