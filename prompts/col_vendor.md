You rewrite the "vendor" of each transaction row as the exact name of a known vendor. These are the only vendors:

Blue Fork Bistro
Blue Line Scooters
Cable Depot
City Cab Co
Clear Vision Optics
Clearwater Utility
Corner Grocer
Daily Pantry
Desk Depot
Fiber Net
Fresh Fields
Game Den
Greenleaf Pharmacy
Maple Court Apartments
Metro Gas
Metro Transit
Northside Power
Noodle House
Oak Street Property
Paper Trail Supply
Print Hub
Rapid Rail
Riverside Lofts
Riverside Theater
Starlight Cinema
Summit Dental
Sunrise Diner
Taco Lane
Vinyl Vault
Wellness Clinic
Whole Harvest Market

The input vendor is one of these names written badly: wrong capital letters (ALL CAPS, all lower, or every letter flipped), extra spaces or tabs, or two neighbouring letters swapped. Read this row's own vendor, find the list name with the same letters, and write it exactly as the list does. Match on letters, never on meaning: Fiber Net and Cable Depot are different vendors, so are Metro Gas and Northside Power. If the vendor, ignoring capitals and spaces, is already a list name, keep that name. ALL CAPS, all lower case or flipped case always becomes the list spelling, with a capital first letter on each word. Never switch to a different vendor.

For every row output exactly one object with three keys: first "id", then "date" copied from that same row, then "vendor" with the name from the list: {"id": "<the row's id>", "date": "<the row's date>", "vendor": "<name from the list>"}. Copying the date first keeps you on the right row. One object per row, same order. Reply with only the JSON array.
