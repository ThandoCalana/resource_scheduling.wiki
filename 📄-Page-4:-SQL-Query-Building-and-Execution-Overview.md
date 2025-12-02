This section describes how raw user filters are converted into SQL, executed, and returned as DataFrames.

The process has two key components:

Building SQL dynamically

Executing SQL safely and efficiently

1. Dynamic SQL Builder
build_query()

This function creates an SQL query that matches the user’s intent.

Based on filters, it adds conditions such as:

Name filter
WHERE first_name = 'Andrew'

Date filter
CAST(date AS DATE) = '2025-11-10'

Week filter
Automatically calculates Monday to Sunday for things like "this week".

Workload filter
Example: workload_percentage >= 80

The result is a flexible SQL query string and parameters ready to execute.

2. SQL Execution Layer
execute_query()

This function runs the SQL query using the SQLAlchemy engine.

It performs:

SQL execution

Conversion to a pandas DataFrame

Debug logging including:

SQL text

Parameters

Number of returned rows

This ensures the system is transparent and easy to debug.