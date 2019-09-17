# SQL Query Commands

SQL, or Structured Query Language, is a language for talking to databases. SQL works with relational databases, meaning that it deals with databases that are structure to hold a bunch of 2D spreadsheets (like Excel).

## Commands
### SELECT
Retrieves data from a database. This is also referred to as a _query_.

Example:
Select query for a specific columns
`SELECT column, another_column, …`
`FROM mytable;`

You can add even more conditions to these queries as well. These conditions include:
* =, !=, < <=, >, >=
* BETWEEN … AND …
* NOT BETWEEN … AND …
* IN (…)
* NOT IN (…)
* =
* != or <>
* LIKE
* NOT LIKE
* %
* -
* IN (…)
* NOT IN (…)
More description: [Link1](https://sqlbolt.com/lesson/select_queries_with_constraints) [Link2](https://sqlbolt.com/lesson/select_queries_with_constraints_pt_2)

Example:
`SELECT column, another_column, …`
`FROM mytable`
`WHERE condition`
    `AND/OR another_condition`
    `AND/OR …;`