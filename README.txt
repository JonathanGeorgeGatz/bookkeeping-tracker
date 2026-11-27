THE BOOKKEEPING TRACKER — free giveaway from the Build It With AI channel (Episode 20)

USE THIS ONE:
  index.html          — THE FINISHED, TESTED TOOL. Open it in any browser (works offline).
                        Press "Try the sample business" to try it, or drop in (or paste)
                        your own bank and card CSV exports (Date, Description, Amount), tick
                        "purchases show as positive numbers" if your card export does
                        that, write your rules, press "Do the books".
                        NEW in v1.1: type each account's statement opening and closing
                        balance and the page ties every account out to its statement.

SAMPLE BUSINESS (entirely fictional — Highrung Window Cleaning, July–September 2026):
  checking.csv        — business checking export (48 rows)
  savings.csv         — business savings export (2 rows)
  visa.csv            — business Visa export, purchases listed as positive (32 rows)
  rules.txt           — the sample rules. Two rows are deliberately left without a rule,
                        so you can see the "Needs a decision" list and the NOT FINAL banner.
  statements.txt      — v1.1: the sample's statement opening/closing balances (the
                        "Try the sample business" button fills them in for you).

THE SECOND OPINION:
  checker.py          — the independent Python implementation of the same written rules.
                        Run: python3 checker.py accounts.json '{"rules": "..."}'
                        (accounts.json = a list of {name, kind, purchasesPositive, text},
                        plus optional "stmtOpen" / "stmtClose" for the statement check).
                        In our tests the page and this checker agreed on 84,323 values
                        across 240 paired runs (v1.0), and on 81,078 values across 243
                        runs with statement balances (v1.1).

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

v1.1 CHANGELOG (November 14, 2026) — the statement tie-out
  Added after a bookkeeper pointed out that a tracker can balance internally even when a real
  payment never made it into the file. The only outside truth is the statement, so now:
  - Each account takes two optional numbers: the statement's opening and closing balance
    (for a credit card, the amount OWED).
  - The page works out the closing balance from your file (opening + every row it used;
    for a card, purchases raise what's owed and payments lower it) and compares it to the
    statement: "Matches the statement ✓", or "Off by $X" with which side has more.
    Refused rows (pending charges, balance-forward lines) are not counted — they aren't on
    your statement either.
  - Any account that doesn't match keeps the books NOT FINAL and names the account. When
    every account matches and nothing is waiting on a decision: "FINAL ... Tied out to N
    statements." A "Download the statement check" button gives you the tie-out as a CSV.
  - With no balances entered, everything works exactly as it did in the episode.
  30-second demo: press "Try the sample business", make the two decisions (ATM → Owner draw,
  CHECK 1043 → Contract labor) — the page says FINAL, tied out to 3 statements. Now delete one
  customer payment row from the checking export (ZELLE TRANSFER FROM CEDAR ROW APTS, $3,600.00)
  and press "Do the books": checking goes off by exactly $3,600.00 ("the statement shows
  $3,600.00 more money in than your file") and the books stay NOT FINAL until it's back.
  PROMPTS.txt and the two first drafts are unchanged — they are the record of the episode.
