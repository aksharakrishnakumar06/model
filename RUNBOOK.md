# Score utility

Python 3.10+; standard library only. Run from project root.
Run: python app.py
Existing checks: python checks.py
Regression: python regression\_check.py (complete expected-value skeleton first)
Actual problem: The scores accumulated and did not restart when calculating for each student.

Cause: The initialization of 0 was set outside of the loop hence it did not initialize to 0 the next time the loop ran.

Fix: Added the initialization of the variable total inside of the calculation loop

Commands ran: git clone https://github.com/aksharakrishnakumar06/model

cd model

ls

git status

pwd

cat RUNBOOK.md

python app.py

python --version

git switch -c fix/student-totals

grep -n 'total' scores.py

notepad scores.py

python checks.py

python regression\_check.py

notepad RUNBOOK.md

notepad regression\_check.py

Limit: non-integer input not tested

