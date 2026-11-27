Each row has a vendor. Set two columns from this list of 31 vendors (vendor => category):

Whole Harvest Market => groceries
Corner Grocer => groceries
Fresh Fields => groceries
Daily Pantry => groceries
Blue Fork Bistro => dining
Taco Lane => dining
Noodle House => dining
Sunrise Diner => dining
Metro Transit => transport
City Cab Co => transport
Rapid Rail => transport
Blue Line Scooters => transport
Northside Power => utilities
Clearwater Utility => utilities
Fiber Net => utilities
Metro Gas => utilities
Maple Court Apartments => rent
Riverside Lofts => rent
Oak Street Property => rent
Starlight Cinema => entertainment
Vinyl Vault => entertainment
Game Den => entertainment
Riverside Theater => entertainment
Greenleaf Pharmacy => health
Summit Dental => health
Wellness Clinic => health
Clear Vision Optics => health
Paper Trail Supply => office
Desk Depot => office
Print Hub => office
Cable Depot => office

For each row:
1. Find the list entry the vendor means (ignore case, spaces and swapped letters).
2. vendor = that entry's name, exactly as written above (Title Case, like "Starlight Cinema").
3. category = that entry's category, exactly as written above (lowercase). Replace whatever the category column said ("housing", "fun", "Travel", "Groceries", a number, or empty).

Examples (vendor, category in -> vendor, category out):
"SUMMIT DENTAL", "medical" -> "Summit Dental", "health"
"rIVERSIDE lOFTS", "housing" -> "Riverside Lofts", "rent"
"Starlight Cinema", "fun" -> "Starlight Cinema", "entertainment"
"City Cab Co", "" -> "City Cab Co", "transport"

Each row keeps ITS OWN vendor: never take a vendor from another row or from the examples.
Change only vendor and category; copy every other value exactly. A row with an empty id is junk: add the key "drop": true to that row object. Never write the word drop inside a column. Never change an id. Return every row, in order, as a JSON array only.
