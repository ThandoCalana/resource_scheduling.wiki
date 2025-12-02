This section covers everything involved in understanding what the user wants, identifying names, interpreting dates or workloads, and preparing filters before SQL is executed.

The system performs four major tasks:

Detect the user’s intent

Recognise follow-up questions

Extract names, dates and times

Detect workload or high-load queries

These steps allow natural language to be converted into structured filters.

1. Intent Detection
extract_query_intent()

This function analyses the user’s message to determine what type of question is being asked.

It can detect:
Chitchat

Examples:

hi

hello

thank you

The assistant replies politely without SQL queries.

Follow-up Questions

Recognises phrases such as:

what about him

and on that day

what about Tuesday

This allows context to carry across multiple messages.

Query Types

The assistant understands whether the user wants:

Meeting details

Availability

Workload or busy periods

Weekly summaries

Comparisons between people

Future meetings

Count of meetings

High load analysis

Extracted Filters

From the question, the system extracts:

Names

Dates

Date ranges

Time blocks

Thresholds (for workload)

These filters feed into the SQL query builder.

2. Name Extraction
extract_name()

This function identifies who the user is asking about.

It can:

Detect human names

Ignore weekdays, months and irrelevant words

Resolve pronouns referring to previous people

Avoid false positives

If no name exists, the query still runs without a name filter.

3. Date and Time Extraction
extract_date_info()

This function reads natural language date expressions such as:

2025-11-10

12/02/2025

tomorrow

next Friday

this week

next month

It converts them into SQL-compatible ISO dates.

It also handles:

Week start and end

Ranges

Relative dates based on today