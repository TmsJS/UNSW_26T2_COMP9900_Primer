# Document your edge case here
- To get marks for this section you will need to explain to your tutor:
1) The edge case you identified
2) How you have accounted for this in your implementation



# Edge Case

## Edge Case Identified

What happens if the database contains no students and the user requests:

GET /stats

In this situation, there are no marks available to calculate the average, minimum, or maximum.

## How I Handled It

Before calculating statistics, I check whether the list of marks is empty.

If there are no marks, the API returns:

{
"count": 0,
"average": 0,
"min": 0,
"max": 0
}

with status code 200.

## Why

Calling min() or max() on an empty list would raise an exception and cause the endpoint to fail.

Returning zeros provides a consistent API response and avoids server errors.
