THE BOOKKEEPING TRACKER — free giveaway from the Build It With AI channel (Episode 20)

USE THIS ONE:
  index.html          — THE FINISHED, TESTED TOOL. Open it in any browser (works offline).
                        Click "Load the sample business" to try it, or paste/pick your
                        own bank and card CSV exports (Date, Description, Amount), tick
                        "purchases show as positive numbers" if your card export does
                        that, write your rules, press "Do the books".

SAMPLE BUSINESS (entirely fictional — Highrung Window Cleaning, July–September 2026):
  checking.csv        — business checking export (48 rows)
  savings.csv         — business savings export (2 rows)
  visa.csv            — business Visa export, purchases listed as positive (32 rows)
  rules.txt           — the sample rules. Two rows are deliberately left without a rule,
                        so you can see the "Needs a decision" list and the NOT FINAL banner.

THE SECOND OPINION:
  checker.py          — the independent Python implementation of the same written rules.
                        Run: python3 checker.py accounts.json '{"rules": "..."}'
                        (accounts.json = a list of {name, kind, purchasesPositive, text}).
                        In our tests the page and this checker agreed on 84,323 values
                        across 240 paired runs.

THE PROMPTS:
  PROMPTS.txt         — all three prompts from the episode, word for word.

THE WRECKAGE (kept so you can see what the episode caught — do NOT use these):
  engine_v1.js        — FIRST DRAFT, NOT THE TOOL. Reads card purchases as sales, counts
                        your own transfers as income and your owner draws as expenses.
  engine_v2.js        — SECOND DRAFT, NOT THE TOOL. Throws out anything that says
                        "TRANSFER" (including customers paying by Zelle), guesses
                        uncategorized rows into Supplies, deducts meals in full.

WHAT IT WILL NOT DO: it doesn't connect to your bank, file a tax return, send invoices or
run payroll. The tax set-aside is your own percentage, not tax advice.
