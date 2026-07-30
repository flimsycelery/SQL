# SQL Mistakes

## Aggregates

❌ COUNT() in WHERE

✅ Use HAVING after GROUP BY.

---

## CASE

Always finish CASE with END.

---

## GROUP BY

Every non-aggregate column must be grouped.

---

## COUNT

One-to-many joins require COUNT(DISTINCT ...).

---

## ROW_NUMBER()

Useful for ranking and pivoting.

---

## REPLACE()

Returns a string.

CAST back before AVG(), SUM(), etc.
