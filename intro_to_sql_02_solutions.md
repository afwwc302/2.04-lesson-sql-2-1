# ![GA](https://ga-dash.s3.amazonaws.com/production/assets/logo-9f88ae6c9c3871690e33280fcf557f33.png) Intro to SQL Module II

This module builds on Module SQL-I and covers filtering data, handling NULL values, joining tables, and using common SQL functions. It continues using BigQuery's public `ncaa_basketball` dataset.

To be able to follow along you would need to have sucessfully setup your Google Cloud Project, BigQuery Sandbox, and have access to the `ncaa_basketball` dataset. If you haven't done so, please refer to the [sql_bigquery_setup_and_schema_exploration.md](../sql-bigquery-setup-and-exploration/sql_bigquery_setup_and_schema_exploration.md) file.


**Dataset:** `bigquery-public-data.ncaa_basketball`

**Learning Objectives:**
* Filter rows using `WHERE` and groups using `HAVING`
* Handle NULL values using `IS NULL` and `IS NOT NULL`
* Join multiple tables using `INNER JOIN` and `LEFT JOIN`
* Combine result sets using `UNION` and `UNION ALL`
* Use common SQL functions for calculations and data manipulation

## Table of Contents
- [ Intro to SQL Module II](#-intro-to-sql-module-ii)
  - [Table of Contents](#table-of-contents)
  - [Filtering Data with `WHERE`](#filtering-data-with-where)
  - [Handling NULL Values](#handling-null-values)
  - [Joining Tables](#joining-tables)
  - [Advanced Joins](#advanced-joins)
  - [Combining Results with UNION](#combining-results-with-union)
  - [Common SQL Functions](#common-sql-functions)
  - [Wildcards](#wildcards)
    - [Time to practice!](#time-to-practice)
  - [Applying what you have learned to a scenario:](#applying-what-you-have-learned-to-a-scenario)
  - [Query Order Reminder](#query-order-reminder)

## Filtering Data with `WHERE`

So far you have learned how to get every row in your table, but what if you only want to get data from certain rows, based on some condition?

The `WHERE` clause filters rows based on conditions:

**Instructor-led demonstration:**
```sql
-- Get all games with more than 20,000 attendees
SELECT 
    scheduled_date,
    h_name AS home_team,
    a_name AS away_team,
    attendance
FROM `bigquery-public-data.ncaa_basketball.mbb_games_sr`
WHERE attendance > 20000
ORDER BY attendance DESC;
```

You can combine multiple conditions using `AND`/`OR`:

```sql
-- Get high-attendance games from a specific season
SELECT 
    scheduled_date,
    h_name AS home_team,
    a_name AS away_team,
    attendance
FROM `bigquery-public-data.ncaa_basketball.mbb_games_sr`
    WHERE attendance > 20000
    AND season = 2017
ORDER BY attendance DESC;
```

**Exercise 1.1:**

1. Find all the teams with venue capacity under 5,000 from the `mbb_teams` table.

```sql
SELECT 
    name AS team_name, --remember: you can use AS to rename the column
    venue_capacity
FROM `bigquery-public-data.ncaa_basketball.mbb_teams`
WHERE venue_capacity < 5000;
```


**Stretch Challenge 1.2:**

1. Find all games where the home team scored more than 100 points and won the game from the `mbb_games_sr` table.

```sql
SELECT 
    scheduled_date,
    h_name AS home_team,
    h_points AS home_points,
    a_points AS away_points
FROM `bigquery-public-data.ncaa_basketball.mbb_games_sr`
WHERE h_points > 100
    AND h_points > a_points;
```

2. Find players who scored more than 200 points in a season. To be able to do this you will have to write a query using a command you haven't learned yet. Hint: you can't use `WHERE` when you are using `GROUP BY`.

```sql
SELECT 
    player_name,
    SUM(points) AS total_points
FROM `bigquery-public-data.ncaa_basketball.mbb_historical_players_games`
GROUP BY player_name
HAVING SUM(points) > 200;
```

Note: `HAVING` is used to filter groups, `WHERE` is used to filter rows. So you need to use `HAVING` when you are using `GROUP BY`.

## Handling NULL Values

NULL represents missing or unknown values. Use IS NULL or IS NOT NULL to filter them:

```sql
-- Find team mascots without a common name
SELECT name as team_name, mascot, mascot_common_name
FROM `bigquery-public-data.ncaa_basketball.mascots`
WHERE mascot_common_name IS NULL;

-- Find team mascots with a common name
SELECT name as team_name, mascot, mascot_common_name
FROM `bigquery-public-data.ncaa_basketball.mascots`
WHERE mascot_common_name IS NOT NULL;

```

Sometimes you can filter out NULL values using boolean logic, for example, getting all games where attendance is not null using >0: 

```sql
SELECT 
    scheduled_date,
    h_name AS home_team,
    attendance
FROM `bigquery-public-data.ncaa_basketball.mbb_games_sr`
WHERE attendance > 0;
```

You can also use the `COALESCE` function to replace NULL values with a default value:

```sql
SELECT 
    COALESCE(mascot_common_name, mascot) AS mascot_name
FROM `bigquery-public-data.ncaa_basketball.mascots`;
```

**Exercise 2.1:**

Find all games where attendance data is not missing (IS NOT NULL). **_Stretch: write the query in a different way (using boolean logic)._**

```sql
SELECT 
    scheduled_date,
    h_name AS home_team,
    attendance
FROM `bigquery-public-data.ncaa_basketball.mbb_games_sr`
WHERE attendance IS NULL;
```

## Joining Tables

You have learned how to get data from a single table, but what if you need to get data from multiple tables in your database? Joins allow you to combine rows from multiple tables based on related columns. 

Before diving into joins, let's review the different types of joins visually:

<p align="center">
  <img src="./assets/sql_joins_all_types.jpg" alt="SQL JOIN Types">
</p>


Now let's look at how to use these joins with our NCAA basketball data:


```sql
-- Get the mascots for each team (joining the mascots table to the teams table)
SELECT 
    t.name AS team_name,
    m.mascot_name,
FROM `bigquery-public-data.ncaa_basketball.mbb_teams` AS t
INNER JOIN `bigquery-public-data.ncaa_basketball.mascots`AS m
    ON t.id = m.id;
```

Note: 

1. In the above query, you used AS to rename the tables (as well as one of the columns), making it easier for us to reference (saves of from having to write the whole path).
2. The default JOIN type BigQuery (and most SQL flavors) is an INNER JOIN, so this query yields the same results as the one above: 

```sql
SELECT 
    t.name AS team_name,
    m.mascot_name,
FROM `bigquery-public-data.ncaa_basketball.mbb_teams` t
JOIN `bigquery-public-data.ncaa_basketball.mascots` m --note INNER part is removed
    ON t.id = m.id;
```

**Exercise 3.1:**  Get the colors for each team

```sql
SELECT 
    t.name AS team_name,
    c.color AS primary_color
FROM `bigquery-public-data.ncaa_basketball.mbb_teams` t
JOIN `bigquery-public-data.ncaa_basketball.team_colors` c
    ON t.id = c.id;
```

## Advanced Joins

You can also join multiple tables and use different types of joins:

```sql
-- Get the team name, mascot, and primary color for each team
SELECT 
    t.name AS team_name,
    m.mascot_name,
    c.color AS primary_color
FROM `bigquery-public-data.ncaa_basketball.mbb_teams` t
INNER JOIN `bigquery-public-data.ncaa_basketball.mascots` m
    ON t.id = m.id
INNER JOIN `bigquery-public-data.ncaa_basketball.team_colors` c
    ON t.id = c.id;
```

```sql
-- Get all teams and their games (if any) using a LEFT JOIN
SELECT 
    t.name AS team_name,
    g.scheduled_date,
    g.attendance
FROM `bigquery-public-data.ncaa_basketball.mbb_teams` t
LEFT JOIN `bigquery-public-data.ncaa_basketball.mbb_games_sr` g
    ON t.id = g.h_id;
```


**Exercise 4.1:**

The marketing team want's to know when each mascot has made an appearance in a game. Could you help them by providing a list of all teams, their mascots, and date of their games? 

_Hint: some teams don't have a mascot name, so you will have to filter them out._

```sql
SELECT 
    t.name AS team_name,
    m.mascot_name,
    g.scheduled_date AS game_date
FROM `bigquery-public-data.ncaa_basketball.mbb_teams` t
LEFT JOIN `bigquery-public-data.ncaa_basketball.mascots` m
    ON t.id = m.id
LEFT JOIN `bigquery-public-data.ncaa_basketball.mbb_games_sr` g
    ON t.id = g.h_id
WHERE m.mascot_name IS NOT NULL;
```


**Stretch Challenge 4.2:**

Write a query that:
1. Gets each team's name and mascot
2. Finds their most recent game date (whether they were home or away team)
3. Orders results from newest to oldest games
4. Excludes any teams that don't have a mascot name in the mascots table


```sql
SELECT 
    t.name AS team_name,
    m.mascot_name,
    MAX(g.scheduled_date) AS last_game_date
FROM `bigquery-public-data.ncaa_basketball.mbb_teams` t
INNER JOIN `bigquery-public-data.ncaa_basketball.mascots` m
    ON t.id = m.id
LEFT JOIN `bigquery-public-data.ncaa_basketball.mbb_games_sr` g
    ON t.id = g.h_id OR t.id = g.a_id  -- Match both home and away games
WHERE m.mascot_name IS NOT NULL
GROUP BY t.name, m.mascot_name
ORDER BY last_game_date DESC;
```

## Combining Results with UNION


**Note:**

`UNION` combines results from multiple SELECT statements into a single result set. For `UNION` to work:

1. Both queries must have the same number of columns
2. Corresponding columns must have compatible data types
3. Column names from the first query will be used in the result

Note you can also use `UNION ALL`, here are the differences:

- `UNION` removes duplicate rows from the combined result
- `UNION ALL` keeps all rows, including duplicates
- `UNION ALL` is faster since it doesn't need to check for duplicates

Visual representation of `UNION` vs `UNION ALL`:

<p align="center">
  <img src="./assets/union-vs-union-all.png" alt="UNION vs UNION ALL" width="500">
</p>


Let's see how this looks in a SQL query:

```sql
-- Get all team names and mascot names in one list
SELECT name AS entity_name, 'team' AS type
FROM `bigquery-public-data.ncaa_basketball.mbb_teams`
UNION ALL
SELECT mascot_name, 'mascot'
FROM `bigquery-public-data.ncaa_basketball.mascots`;
```




**Note:** You have just learned about the most common types of joins, if you are curious, you can read more about another one: [Cross Join](https://www.w3schools.com/mysql/mysql_join_cross.asp)


## Common SQL Functions

SQL provides many built-in functions. Below you will learn about some common ones.

For a full list of functions, you can follow this link: https://cloud.google.com/bigquery/docs/reference/standard-sql/functions-and-operators


Now, lets start with a functions that makes it easier for you to work with dates:

```sql
-- Date functions
SELECT 
    scheduled_date,
    EXTRACT(YEAR FROM scheduled_date) AS year,
    EXTRACT(MONTH FROM scheduled_date) AS month
FROM `bigquery-public-data.ncaa_basketball.mbb_games_sr`
LIMIT 5;
```


Next, lets learn about some math functions:

```sql
-- Math functions
SELECT 
    h_points,
    a_points,
    ABS(h_points - a_points) AS point_difference,
    ROUND(h_points * 1.1, 0) AS points_with_bonus
FROM `bigquery-public-data.ncaa_basketball.mbb_games_sr`
LIMIT 5;
```

Next, lets learn about some string functions:

```sql
-- String functions
SELECT 
    UPPER(name) AS upper_name,
    LOWER(market) AS lower_market,
    LENGTH(name) AS name_length
FROM `bigquery-public-data.ncaa_basketball.mbb_teams`
LIMIT 5;
```

**Exercise 5.1:**
What is the max attendance for each season?

```sql
SELECT 
    season,
    MAX(attendance) AS max_attendance
FROM `bigquery-public-data.ncaa_basketball.mbb_games_sr`
GROUP BY season
ORDER BY season DESC;
```

**Stretch challenge 5.2:**
Calculate the average point difference between home and away teams for each season.

```sql
SELECT 
    season,
    AVG(ABS(h_points - a_points)) AS avg_point_difference
FROM `bigquery-public-data.ncaa_basketball.mbb_games_sr`
GROUP BY season
ORDER BY season DESC;
```



You can also use LIKE to filter strings. For example, get all team player names that names have the word "Smith" in them.

## Wildcards

What is a wildcard?

Imagine you're searching a big library:

Think of your database as a giant library, and each table within it is like a shelf of books. Each column in your table is like a specific piece of information written on each book.

Now, let's say you want to find books with "magic" in the title. You don't know if it's "The Magic Treehouse," "A Wizard's Magic," or "The Magic of Unicorns." You don't want to search for each of those separately.

Wildcards to the Rescue!

In SQL, **wildcards** are like special symbols you can use in your search to find a broader range of results, just like using a less specific term when searching in the library.

We can use `LIKE` and wildcards (%) to broaden our string filters:

```SQL
-- Get a list of players' first and last names where their first name starts with the letter "R"
SELECT first_name, last_name
FROM `bigquery-public-data.ncaa_basketball.mbb_players_games_sr`
WHERE first_name LIKE 'R%';
```

```SQL
-- Get a list of players' first and last names where their last name ends with the letter "r"
SELECT first_name, last_name
FROM `bigquery-public-data.ncaa_basketball.mbb_players_games_sr`
WHERE last_name LIKE '%r';
```

```SQL
-- Get a list of players' first and last names where their last name contains the letter "r"
SELECT first_name, last_name
FROM `bigquery-public-data.ncaa_basketball.mbb_players_games_sr`
WHERE last_name LIKE '%r%';
```

Notes:

- `ILIKE` is a case insensitive `LIKE`. (Note: available in PostgreSQL, not in others)
- You can negate a `LIKE` with `NOT LIKE`.

### Time to practice!


**Exercise 6.1:**

- Find all the mascot names that start with the letter `P`.
```SQL
SELECT mascot_name
FROM `bigquery-public-data.ncaa_basketball.mascots`
WHERE mascot_name LIKE 'P%';
```

**Stretch exercise 6.2:**

- Find the first and last names of all players with a last name that contains the word "Smith".

```sql
SELECT 
    first_name,
    last_name
FROM `bigquery-public-data.ncaa_basketball.mbb_players_games_sr`
WHERE last_name LIKE '%Smith%';
```

## Applying what you have learned to a scenario: 

**Scenario: "Basketball Data Analyst Role"**

You've just been hired as a Data Analyst by the new owners of a college basketball team. They're passionate about using data to drive decisions (inspired by "Moneyball") they want you to use your SQL skills to help them with:

**"Deep Dive into Performance"**

1. Analyzing team performance patterns
   - Query: Filter games by point difference (WHERE)
   - Query: Find teams with consistent high scores (GROUP BY)
   - Query: Compare home vs away performance (JOIN)

2. Understanding venue impact
   - Query: Correlate venue size with attendance (JOIN)
   - Query: Find games with NULL attendance records (NULL handling)
   - Query: Compare conference performance (Advanced JOINs)

3. Conference analysis
   - Query: Combine regular season and playoff data (UNION)
   - Query: Calculate conference-wide statistics (SQL Functions)
   - Query: Find top-performing conferences (GROUP BY, HAVING)



## Query Order Reminder

Your SQL clauses have to be in a specific order, otherwise you'll throw an exception.

1. `SELECT` - What columns do you want?
2. `FROM` - Which table?
3. `WHERE` - What conditions must be met? 
4. `GROUP BY` - What groups do you want to see?
5. `HAVING` - What conditions must be met for groups? 
6. `ORDER BY` - How do you want to order the results?
7. `LIMIT` - How many rows do you want to return?


Remember: "Select From Join Where Group Having Order Limit" 