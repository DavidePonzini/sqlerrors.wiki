This repository provides a lightweight SQL error taxonomy aimed at supporting uniform error classification in educational and automated settings.

It is based on the taxonomy proposed by Taipalus et al. [1], with revisions introduced in our work to address ambiguities and limitations encountered when applying the taxonomy in automated SQL error-detection pipelines. The revised taxonomy refines error definitions, clarifies labels, and improves suitability for algorithmic classification.

# Top-level categories

SQL errors can be organized into four categories:

1. **Syntax errors:** the query contains invalid SQL syntax and cannot be executed. No result set is produced.  
   - *Example:* `SELECT WHERE *;`  
   - This query is invalid since it's missing which columns to select, the entire `FROM` clause, and it has an invalid condition in the `WHERE` clause.

2. **Semantic errors:** the query produces a result set which is always useless, regardless of the data present in the database, and regardless of its data demand.  
   - *Example:* `SELECT * FROM table WHERE 1=0;`  
   - Regardless of the data demand, this query will always return an empty set, since the condition is always false.

3. **Logic errors:** the query produces a valid set, but it does not satisfy its data demand.  
   - *Example:* `SELECT cID FROM customer WHERE city = 'Turin';`  
   - *Data demand:* Select the IDs of customers who live in Genoa  
   - This query is valid, but it does not satisfy the data demand, since it lists the IDs of customers who live in Turin, instead of those who live in Genoa.

4. **Complications:** the query satisfies its data demand, but in an overly complex way.  
   - *Example:* `SELECT city FROM store GROUP BY city;`  
   - *Data demand:* List all cities in which stores are located, without repetitions.  
   - Even though the query returns the correct result, using `GROUP BY` (instead of `SELECT DISTINCT`) just to remove duplicate values is both less efficient and harder to read.

# Taxonomy

**Error definitions:** see [Error Definitions](wiki/Error-definitions).


## Syntax errors
| Subcategory | ID  | Name
| :---------- | :-: | :---
| **Ambiguous database object**
|             | 1   | [Ambiguous column](wiki/Error-definitions#ambiguous-column)
|             | 2   | [Ambiguous function](wiki/Error-definitions#ambiguous-function)
| **Undefined database object**
|             | 3   | [Undefined column](wiki/Error-definitions)
|             | 4   | [Undefined function](wiki/Error-definitions)
|             | 5   | [Undefined parameter](wiki/Error-definitions)
|             | 6   | [Undefined object](wiki/Error-definitions)
|             | 7   | [Invalid schema name](wiki/Error-definitions)
|             |     | [Misspellings](wiki/Error-definitions)
|             |     | [Synonyms](wiki/Error-definitions)
|             |     | [Omitting quotes around character data](wiki/Error-definitions)
| **Data type mismatch**
|             |     | [Failure to specify column name twice](wiki/Error-definitions)
|             |     | [Data type mismatch](wiki/Error-definitions)
| **Illegal aggregate function placement**
|             |     | [Using aggregate function outside SELECT or HAVING](wiki/Error-definitions)
|             |     | [Grouping error: aggregate functions cannot be nested](wiki/Error-definitions)
| **Illegal or insufficient grouping**
|             |     | [Grouping error: extraneous or omitted grouping column](wiki/Error-definitions)
|             |     | [Strange HAVING: HAVING without GROUP BY](wiki/Error-definitions)
| **Common syntax error**
|             |     | [Confusing function with function parameter](wiki/Error-definitions)
|             |     | [Using WHERE twice](wiki/Error-definitions)
|             |     | [Omitting the FROM clause](wiki/Error-definitions)
|             |     | [Comparison with NULL](wiki/Error-definitions)
|             |     | [Omitting the semicolon](wiki/Error-definitions)
|             |     | [Date time field overflow](wiki/Error-definitions)
|             |     | [Duplicate clause](wiki/Error-definitions)
|             |     | [Using an undefined correlation name](wiki/Error-definitions)
|             |     | [Too many columns in subquery](wiki/Error-definitions)
|             |     | [Confusing table names with column names](wiki/Error-definitions)
|             |     | [Restriction in SELECT clause (e.g., SELECT fee >10)](wiki/Error-definitions)
|             |     | [Projection in WHERE clause (e.g., WHERE firstname, surname)](wiki/Error-definitions)
|             |     | [Confusing the order of keywords (e.g., FROM customer SELECT fee)](wiki/Error-definitions)
|             |     | [Confusing the logic of keywords (e.g. grouping instead of ordering)](wiki/Error-definitions)
|             |     | [Confusing the syntax of keywords (e.g., LIKE ('A,' 'B'))](wiki/Error-definitions)
|             |     | [Omitting commas](wiki/Error-definitions)
|             |     | [Curly, square or unmatched brackets](wiki/Error-definitions)
|             |     | [IS where not applicable](wiki/Error-definitions)
|             |     | [Nonstandard keywords or standard keywords in wrong context](wiki/Error-definitions)
|             |     | [Nonstandard operators (e.g., &&, \|\| or ==)](wiki/Error-definitions)
|             |     | [Additional semicolon](wiki/Error-definitions)


## Semantic errors
| Subcategory | ID  | Name
| :---------- | :-: | :---
|             |     | 

## Logic errors
| Subcategory | ID  | Name
| :---------- | :-: | :---
|             |     | 

## Complications
| Subcategory | ID  | Name
| :---------- | :-: | :---
|             |     | 


# References

[1] Toni Taipalus, Mikko Siponen, and Tero Vartiainen. 2018. *Errors and Complications in SQL Query Formulation.* ACM Trans. Comput. Educ. 18, 3, Article 15 (September 2018), 29 pages. https://doi.org/10.1145/3231712
