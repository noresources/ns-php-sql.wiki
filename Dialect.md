Differences between DBMS SQL dialects
=======================================

This page reports a non exhaustive list of differences in the SQL language on some common DBMS.

# Data

## Date & Time

PostgreSQL always output timestamp in the PostgreSQL server current time zone.

# Query language 

## Result column aliases

* Result column aliases are not avaiable in WHERE and HAVING clauses except in SQLite.
* Result column aliases defined in UNIONed queries cannot be used in ORDER BY clause except in SQLite.

## Expressions in DEFAULT column constraint

# Default values in INSERT queries

## ORDER BY columns

In a basic query, columns of an ORDER BY clause could be

* Any column of the main or joined table.
* A result column expression alias.

In a *unioned* query

* A column name appearing in the result columns
* A result column expression alias.

# Structure

## Temporary objects

Depending on DBMS, temporary objects may resides in the global scope (SQLite), a special namespace (PostgreSQL) or in any namespace (MySQL).