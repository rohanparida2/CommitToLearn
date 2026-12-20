# Chapter 13: SQL Queries Practice for Interviews (important)

Tables used: `staff(staff_id, given_name, family_name, division, pay, hire_date)`, `role(staff_ref_id, role_name)`, `incentive(staff_ref_id, ...)`

```sql
-- 1. Show every staff member's first name, naming the result column EMPLOYEE_NAME
SELECT given_name AS EMPLOYEE_NAME FROM staff;

-- 2. Return first names in UPPER-case
SELECT UPPER(given_name) FROM staff;

-- 3. List every distinct division represented in the staff table
SELECT DISTINCT division FROM staff;

-- 4. Grab the first three characters of each given name
SELECT SUBSTRING(given_name,1,3) FROM staff;

-- 5. Find where the letter B occurs in the name Siddharth
SELECT INSTR(given_name, 'B') FROM staff WHERE given_name = 'Siddharth';

-- 6. Trim spaces on the right of first names
SELECT RTRIM(given_name) FROM staff;

-- 7. Trim spaces on the left of division names
SELECT LTRIM(division) FROM staff;

-- 8. Show each unique division together with its length
SELECT division, LENGTH(division) FROM staff GROUP BY division;

-- 9. Replace every lowercase a with uppercase A in first names
SELECT REPLACE(given_name, 'a', 'A') FROM staff;

-- 10. Combine first and last names into a single column FULL_NAME
SELECT CONCAT(given_name,' ',family_name) AS FULL_NAME FROM staff;

-- 11. Display all staff details, ordered by first name A-Z
SELECT * FROM staff ORDER BY given_name ASC;

-- 12. Display all staff, ordered by first name A-Z and division Z-A
SELECT * FROM staff ORDER BY given_name ASC, division DESC;

-- 13. Pull the records for employees named Arjun or Rohan
SELECT * FROM staff WHERE given_name IN ('Arjun', 'Rohan');

-- 14. Return everyone except Arjun and Rohan
SELECT * FROM staff WHERE given_name NOT IN ('Arjun', 'Rohan');

-- 15. Show workers whose division starts with "Finan"
SELECT * FROM staff WHERE division LIKE 'Finan%';

-- 16. Get staff whose first name contains the letter a anywhere
SELECT * FROM staff WHERE LOWER(given_name) LIKE '%a%';

-- 17. Fetch staff whose first name ends with a
SELECT * FROM staff WHERE LOWER(given_name) LIKE '%a';

-- 18. Fetch staff whose six-letter first name ends with h
SELECT * FROM staff WHERE given_name LIKE '_____h' AND LENGTH(given_name) = 6;

-- 19. Show employees with pay between 100000 and 500000 (inclusive)
SELECT * FROM staff WHERE pay BETWEEN 100000 AND 500000;

-- 20. List staff who joined in February 2014
SELECT * FROM staff WHERE YEAR(hire_date) = 2014 AND MONTH(hire_date) = 2;

-- 21. Count how many people work in the Finance division
SELECT division, COUNT(*) FROM staff WHERE division = 'Finance';

-- 22. Return full names of staff earning 50000 - 100000
SELECT CONCAT(given_name, ' ', family_name) FROM staff WHERE pay BETWEEN 50000 AND 100000;

-- 23. Show each division with its head-count, highest first
SELECT division, COUNT(staff_id) AS total_staff FROM staff GROUP BY division ORDER BY total_staff DESC;

-- 24. List employees who also appear as Supervisor in the role table
SELECT * FROM staff AS s INNER JOIN role AS r ON s.staff_id = r.staff_ref_id
WHERE r.role_name = 'Supervisor';

-- 25. Find role titles held by more than one person
SELECT role_name, COUNT(*) AS cnt FROM role GROUP BY role_name HAVING cnt > 1;

-- 26. Return only rows with odd staff_ids
SELECT * FROM staff WHERE MOD(staff_id, 2) != 0;

-- 27. Return only rows with even staff_ids
SELECT * FROM staff WHERE MOD(staff_id, 2) = 0;

-- 28. Clone the entire staff table into staff_copy
CREATE TABLE staff_copy LIKE staff;
INSERT INTO staff_copy SELECT * FROM staff;

-- 29. Show rows common to both staff and its copy (by id)
SELECT s.* FROM staff s INNER JOIN staff_copy USING (staff_id);

-- 30. Show staff records that are not in the copy
SELECT s.* FROM staff s LEFT JOIN staff_copy USING (staff_id)
WHERE staff_copy.staff_id IS NULL;

-- 31. Display today's date and current timestamp
SELECT CURDATE(); SELECT NOW();

-- 32. Fetch the top 5 highest-paid employees
SELECT * FROM staff ORDER BY pay DESC LIMIT 5;

-- 33. Get the 5th-highest salary using LIMIT
SELECT * FROM staff ORDER BY pay DESC LIMIT 1 OFFSET 4;

-- 34. Find the 5th-highest salary without LIMIT
SELECT pay FROM staff s1
WHERE 4 = (SELECT COUNT(DISTINCT s2.pay) FROM staff s2 WHERE s2.pay >= s1.pay);

-- 35. List employees who share the same salary with someone else
SELECT s1.* FROM staff s1 JOIN staff s2 ON s1.pay = s2.pay AND s1.staff_id <> s2.staff_id;

-- 36. Return the second-highest salary overall
SELECT MAX(pay) FROM staff WHERE pay NOT IN (SELECT MAX(pay) FROM staff);

-- 37. Show every row twice (duplicate output)
SELECT * FROM (SELECT * FROM staff UNION ALL SELECT * FROM staff) AS dup ORDER BY staff_id;

-- 38. List staff IDs that do not receive bonuses
SELECT staff_id FROM staff WHERE staff_id NOT IN (SELECT staff_ref_id FROM incentive);

-- 39. Select the first 50% of rows (by id order)
SELECT * FROM staff ORDER BY staff_id LIMIT (SELECT COUNT(*) / 2 FROM staff);

-- 40. Return divisions that have fewer than four employees
SELECT division, COUNT(*) AS headcount FROM staff GROUP BY division HAVING headcount < 4;

-- 41. Show every division with its employee count
SELECT division, COUNT(*) AS headcount FROM staff GROUP BY division;

-- 42. Fetch the very last row in the table (largest id)
SELECT * FROM staff WHERE staff_id = (SELECT MAX(staff_id) FROM staff);

-- 43. Fetch the very first row in the table (smallest id)
SELECT * FROM staff WHERE staff_id = (SELECT MIN(staff_id) FROM staff);

-- 44. Display the last five rows, ordered naturally
SELECT * FROM (SELECT * FROM staff ORDER BY staff_id DESC LIMIT 5) ORDER BY staff_id;

-- 45. For each division, list the employee(s) with the top salary
SELECT s.division, s.given_name, s.pay
FROM (SELECT division, MAX(pay) AS top_pay FROM staff GROUP BY division) t
JOIN staff s ON t.division = s.division AND t.top_pay = s.pay;

-- 46. Pull the three highest distinct salaries via a correlated sub-query
SELECT DISTINCT pay FROM staff s1
WHERE 3 >= (SELECT COUNT(DISTINCT pay) FROM staff s2 WHERE s2.pay > s1.pay)
ORDER BY pay DESC;

-- 47. Pull the three lowest distinct salaries via a correlated sub-query
SELECT DISTINCT pay FROM staff s1
WHERE 3 >= (SELECT COUNT(DISTINCT pay) FROM staff s2 WHERE s2.pay < s1.pay)
ORDER BY pay;

-- 48. Generic formula for the n-th highest salary
SELECT DISTINCT pay FROM staff s1
WHERE :n >= (SELECT COUNT(DISTINCT pay) FROM staff s2 WHERE s1.pay <= s2.pay)
ORDER BY s1.pay DESC;

-- 49. Show total payroll cost per division, highest first
SELECT division, SUM(pay) AS total_pay FROM staff GROUP BY division ORDER BY total_pay DESC;

-- 50. List names of the employee(s) earning the absolute max salary
SELECT given_name, family_name, pay FROM staff WHERE pay = (SELECT MAX(pay) FROM staff);
```

> Note: the PDF's solutions for #21 and #39 have small issues in standard SQL (#21 needs `GROUP BY division` when selecting `division` alongside `COUNT(*)`, and #39 `LIMIT` with a subquery isn't allowed in MySQL). I kept them exactly as printed.