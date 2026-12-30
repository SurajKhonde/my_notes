# PostgreSQL — 100 SQL Practice Questions

**Database:** demo (Airlines, Postgres Professional September 2025 edition)  
**Target:** PostgreSQL 17 · `bookings` schema · `demo-20250901-1y.sql.gz`  
**Practice:** 30 easy → 40 medium → 30 hard.

## How to use this workbook

1. Open Table Data in PostgreSQL Explorer to see the actual columns and sample records.
2. Read the question; use its hint only if stuck.
3. Write your own SQL in SQL Editor, then run it with **Ctrl + Enter**.
4. Compare your result against the answer in Part 2. Multiple valid SQL solutions can exist.
5. Tick a question only when you can explain every clause of your solution.

All 100 answers are **read-only** SELECT or WITH queries. Run them one at a time. The Explorer's 300-row response cap only limits displayed results; it does not limit the underlying aggregation work. Several medium/hard questions scan large tables and may time out in the local Explorer; test with smaller date ranges or use a read-only PostgreSQL session in pgAdmin/psql. No schema changes, inserts, updates, or deletions are required. Date ranges use UTC unless explicitly noted. Use `bookings.now()` for snapshot-relative dates rather than the current wall clock.

## Database map

| Object | What you will practice with |
|---|---|
| `bookings.airplanes` | Airplane types, range and speed |
| `bookings.airplanes_data` | JSONB model translations |
| `bookings.airports` | Airport codes, cities, countries and time zones |
| `bookings.airports_data` | JSONB airport translations and coordinates |
| `bookings.bookings` | Booking references, dates and total amounts |
| `bookings.tickets` | Passenger information and outbound/return tickets |
| `bookings.segments` | Ticket-to-flight links with fare class and price |
| `bookings.boarding_passes` | Seat assignments and boarding information |
| `bookings.flights` | Scheduled and actual flight timestamps, route and status |
| `bookings.routes` | Airport pairs, aircraft, validity ranges and weekday arrays |
| `bookings.seats` | Seat definitions for airplane models |
| `bookings.timetable` | Flight records combined with applicable route and local times |

**Important joins:**

- `bookings.book_ref → tickets.book_ref`
- `tickets.ticket_no → segments.ticket_no`
- `flights.flight_id → segments.flight_id`
- Match a boarding pass to a segment using **both** `ticket_no` and `flight_id`.
- When joining flights to routes, use `route_no` **and** `routes.validity @> flights.scheduled_departure`. Joining only by route number may multiply rows across validity periods. The `timetable` view handles the temporal join for you.
- Get airplane seat capacity using `airplane_code`, not a count of airplane models.

**Quick reference:** `SUM(model)` is invalid because model is text. Use `COUNT(*)` to count records per group or `SUM(range)` to sum numeric values. Do not treat summed segment prices or booked amounts as settled revenue.

## Part 1 — Practice questions

### Easy — Q01–Q30

*SELECT, predicates, sorting, aggregates, null checks and CASE*

- [ ] **Q01. Explore aircraft** — Display every airplane model and its specifications.
  - *Hint:* SELECT *. [Solution](#answer-01)
- [ ] **Q02. Column projection** — Display only airplane_code and model, ordered by code.
  - *Hint:* SELECT columns, ORDER BY. [Solution](#answer-02)
- [ ] **Q03. Long-range airplanes** — Find airplanes whose range is greater than 6,000 km.
  - *Hint:* WHERE. [Solution](#answer-03)
- [ ] **Q04. Fast and long range** — Find airplanes with speed at least 800 km/h and range at least 5,000 km.
  - *Hint:* AND. [Solution](#answer-04)
- [ ] **Q05. Range band** — Find airplanes with flying range between 3,000 and 7,000 km, inclusive.
  - *Hint:* BETWEEN. [Solution](#answer-05)
- [ ] **Q06. Search by model** — Find airplane models containing 'Boeing', ignoring case.
  - *Hint:* ILIKE. [Solution](#answer-06)
- [ ] **Q07. Top five airplanes** — Return the five airplanes with the greatest range. Break ties using airplane_code.
  - *Hint:* ORDER BY, LIMIT. [Solution](#answer-07)
- [ ] **Q08. All airport countries** — List unique country names alphabetically.
  - *Hint:* DISTINCT. [Solution](#answer-08)
- [ ] **Q09. Airport directory** — Show the first 20 airports sorted by country, city and airport code.
  - *Hint:* ORDER BY multiple columns. [Solution](#answer-09)
- [ ] **Q10. Flight statuses** — Find all distinct flight status values.
  - *Hint:* DISTINCT. [Solution](#answer-10)
- [ ] **Q11. Scheduled flights** — Retrieve the earliest 20 scheduled flights (status = Scheduled).
  - *Hint:* WHERE, ORDER BY. [Solution](#answer-11)
- [ ] **Q12. Two flight states** — List 30 flights with status Delayed or Cancelled.
  - *Hint:* IN. [Solution](#answer-12)
- [ ] **Q13. Missing departures** — Find 25 flights that have no actual departure timestamp.
  - *Hint:* IS NULL. [Solution](#answer-13)
- [ ] **Q14. Finished flights** — Find 25 flights having both actual departure and arrival timestamps.
  - *Hint:* IS NOT NULL. [Solution](#answer-14)
- [ ] **Q15. Booking amount filter** — Return the 20 most expensive bookings costing at least 100,000.
  - *Hint:* numeric WHERE. [Solution](#answer-15)
- [ ] **Q16. Booking time range** — Return 20 bookings created in October 2025 UTC. Use an inclusive start and exclusive end.
  - *Hint:* Half-open timestamp interval. [Solution](#answer-16)
- [ ] **Q17. Economy seats** — Show the first 30 seat definitions for the Economy class.
  - *Hint:* WHERE text. [Solution](#answer-17)
- [ ] **Q18. Premium segments** — Show 20 Business or Comfort segments priced above 20,000.
  - *Hint:* IN, AND. [Solution](#answer-18)
- [ ] **Q19. Return tickets** — List 20 return tickets, including passenger name and booking reference.
  - *Hint:* Boolean. [Solution](#answer-19)
- [ ] **Q20. Passenger name search** — Find 20 passenger tickets where the name begins with 'Alex', ignoring case.
  - *Hint:* ILIKE. [Solution](#answer-20)
- [ ] **Q21. Pagination** — Return the second page of 20 airports, sorted by airport code.
  - *Hint:* LIMIT and OFFSET. [Solution](#answer-21)
- [ ] **Q22. Total airplane models** — Count airplane model records.
  - *Hint:* COUNT(*). [Solution](#answer-22)
- [ ] **Q23. Airport country count** — Count distinct countries represented by airports.
  - *Hint:* COUNT(DISTINCT). [Solution](#answer-23)
- [ ] **Q24. Flight count per status** — Count flights grouped by status, largest count first.
  - *Hint:* GROUP BY. [Solution](#answer-24)
- [ ] **Q25. Range statistics** — Calculate minimum, maximum and average airplane range.
  - *Hint:* MIN, MAX, AVG. [Solution](#answer-25)
- [ ] **Q26. Total booked value** — Calculate the total value stored in all bookings.
  - *Hint:* SUM numeric values. [Solution](#answer-26)
- [ ] **Q27. Seats by class** — Count seats for each fare class across all airplane configurations.
  - *Hint:* GROUP BY. [Solution](#answer-27)
- [ ] **Q28. Cities with many airports** — Find country/city combinations with at least two airports.
  - *Hint:* HAVING. [Solution](#answer-28)
- [ ] **Q29. Calculate scheduled duration** — For 30 flights, show the scheduled duration in minutes.
  - *Hint:* Timestamp subtraction, EXTRACT. [Solution](#answer-29)
- [ ] **Q30. Categorize aircraft range** — Assign Short-range (<3000 km), Medium-range (3000–6999), or Long-range (>=7000) to each model.
  - *Hint:* CASE. [Solution](#answer-30)

### Medium — Q31–Q70

*Joins, subqueries, dates, grouping, arrays and JSONB*

- [ ] **Q31. Airplane cabin capacity** — Join airplanes and seats to count the capacity of each airplane model, including models with no seats.
  - *Hint:* LEFT JOIN, COUNT(non-null key). [Solution](#answer-31)
- [ ] **Q32. Seat class capacity** — Count seats per airplane model and fare class.
  - *Hint:* INNER JOIN, GROUP BY. [Solution](#answer-32)
- [ ] **Q33. Route airport names** — Display 30 distinct routes and both endpoint airport names (one row per distinct route/endpoints).
  - *Hint:* Join the same view twice, DISTINCT. [Solution](#answer-33)
- [ ] **Q34. Timetable with aircraft** — Show 30 flights with their route, departure/arrival codes and actual airplane model.
  - *Hint:* JOIN timetable with airplanes. [Solution](#answer-34)
- [ ] **Q35. Booking-ticket details** — For 30 tickets, show ticket number, passenger name, booking date and booking total.
  - *Hint:* JOIN on book_ref. [Solution](#answer-35)
- [ ] **Q36. Passengers per booking** — Find 20 bookings containing the greatest number of distinct passengers, not tickets.
  - *Hint:* COUNT(DISTINCT passenger_id). [Solution](#answer-36)
- [ ] **Q37. Multileg tickets** — Find 30 tickets containing at least two flight segments.
  - *Hint:* GROUP BY ticket_no, HAVING. [Solution](#answer-37)
- [ ] **Q38. Ticket cost** — Calculate the cost of each ticket from its segments. Return 20 highest costs.
  - *Hint:* SUM(price). [Solution](#answer-38)
- [ ] **Q39. Segment details** — Show 30 segments with passenger name, flight route, fare and segment price.
  - *Hint:* Three-table join. [Solution](#answer-39)
- [ ] **Q40. Seat assignment** — Show 30 assigned seats with passenger name, flight ID and seat number.
  - *Hint:* Join boarding_passes and tickets. [Solution](#answer-40)
- [ ] **Q41. Boarding pass and fare** — Display 30 boarding passes with the corresponding segment class and price.
  - *Hint:* Composite join key. [Solution](#answer-41)
- [ ] **Q42. Segments without boarding pass** — Find 30 purchased segments that have no matching boarding pass.
  - *Hint:* LEFT JOIN anti-join on both keys. [Solution](#answer-42)
- [ ] **Q43. Flights with no segments** — Return 30 flights that have no sold segments.
  - *Hint:* NOT EXISTS. [Solution](#answer-43)
- [ ] **Q44. Price by fare class** — For each fare class, show segment count, total price and rounded average price.
  - *Hint:* Aggregate multiple metrics. [Solution](#answer-44)
- [ ] **Q45. Bookings above average** — Find 25 bookings above the overall average booking value.
  - *Hint:* Scalar subquery. [Solution](#answer-45)
- [ ] **Q46. Monthly booking sales** — Calculate booking count and total booked value by UTC calendar month.
  - *Hint:* DATE_TRUNC, GROUP BY. [Solution](#answer-46)
- [ ] **Q47. Daily flight traffic** — Count flights scheduled by UTC date during October 2025.
  - *Hint:* Date grouping with index-friendly time filter. [Solution](#answer-47)
- [ ] **Q48. Actual departure delay** — Find 30 flights that departed over one hour late, ordered by delay.
  - *Hint:* Interval comparison. [Solution](#answer-48)
- [ ] **Q49. Average arrival delay** — Calculate each route's average actual arrival delay in minutes for flights with an actual arrival, including early arrivals.
  - *Hint:* AVG interval in seconds. [Solution](#answer-49)
- [ ] **Q50. Delay status classification** — For 30 flights with actual departures, label delays greater than 15 minutes as Late; all others as Within threshold.
  - *Hint:* CASE and interval. [Solution](#answer-50)
- [ ] **Q51. Cancellation percentage** — For each route, calculate cancellation percentage across all scheduled flight records; show 20 highest.
  - *Hint:* FILTER, numeric division. [Solution](#answer-51)
- [ ] **Q52. Airport departure traffic** — Count scheduled flight records departing from each airport; include airports with zero departures.
  - *Hint:* LEFT JOIN to timetable. [Solution](#answer-52)
- [ ] **Q53. Airport destination diversity** — Find 20 airports connecting to the greatest number of distinct destinations across all route validity periods.
  - *Hint:* COUNT(DISTINCT). [Solution](#answer-53)
- [ ] **Q54. Domestic vs international** — Classify distinct departure/arrival airport pairs as domestic or international and count each category.
  - *Hint:* DISTINCT pairs, two joins, CASE. [Solution](#answer-54)
- [ ] **Q55. Airports used in either direction** — Return all unique airport codes used as departure or arrival airports in routes.
  - *Hint:* UNION. [Solution](#answer-55)
- [ ] **Q56. Only departure airports** — Find airport codes used for departures but never for arrivals across all routes.
  - *Hint:* EXCEPT. [Solution](#answer-56)
- [ ] **Q57. Airplane model translations** — Extract English and Russian airplane model names directly from their JSONB data.
  - *Hint:* JSONB ->>. [Solution](#answer-57)
- [ ] **Q58. Airports JSON key existence** — Find airports whose city translation contains an English entry; show both English city and country.
  - *Hint:* JSONB ? operator. [Solution](#answer-58)
- [ ] **Q59. Weekend routes** — Find 30 route-period records that operate on either Saturday or Sunday.
  - *Hint:* Array overlap &&. [Solution](#answer-59)
- [ ] **Q60. Everyday routes** — Find distinct route numbers that operate all seven days in at least one validity window.
  - *Hint:* Array containment @>. [Solution](#answer-60)
- [ ] **Q61. Route validity on date** — Find routes valid at 2025-11-01 00:00 UTC.
  - *Hint:* Range contains timestamp @>. [Solution](#answer-61)
- [ ] **Q62. Correct route version** — Join flights to their applicable routes using the route number AND scheduled departure within validity. Return 30 flights with aircraft code.
  - *Hint:* Temporal join (do not join on route_no alone). [Solution](#answer-62)
- [ ] **Q63. Upcoming flights in the snapshot** — List the next 30 flights with scheduled departure at or after the database snapshot and status Scheduled.
  - *Hint:* bookings.now(). [Solution](#answer-63)
- [ ] **Q64. First name extraction** — For 30 tickets, extract the first space-separated word of passenger_name.
  - *Hint:* SPLIT_PART. [Solution](#answer-64)
- [ ] **Q65. Booking lead time** — For 30 segments, calculate hours between booking creation and the flight's scheduled departure.
  - *Hint:* Join four tables through their correct keys. [Solution](#answer-65)
- [ ] **Q66. Fare-class pivot** — Show each airplane configuration's Economy, Comfort and Business seat totals in separate columns.
  - *Hint:* COUNT(*) FILTER. [Solution](#answer-66)
- [ ] **Q67. Flight sales summary** — Show the 20 flights with greatest total segment value, with number of sold segments.
  - *Hint:* JOIN and GROUP BY. [Solution](#answer-67)
- [ ] **Q68. Zero-filled sales** — Show 30 flights and their sold value, displaying zero for flights with no segments.
  - *Hint:* LEFT JOIN + COALESCE. [Solution](#answer-68)
- [ ] **Q69. Repeated passengers** — Find 20 passengers who appear on tickets from at least three distinct bookings.
  - *Hint:* HAVING COUNT(DISTINCT). [Solution](#answer-69)
- [ ] **Q70. JSON array of seats** — Create one JSON array of seat numbers per airplane and fare class, sorting by seat number.
  - *Hint:* JSONB_AGG with ORDER BY. [Solution](#answer-70)

### Hard — Q71–Q100

*Windows, analytics, audits, recursion, pagination and catalog inspection*

- [ ] **Q71. Third most expensive booking amount** — Return the third-highest distinct booking amount and all information needed to identify up to 30 bookings at that amount.
  - *Hint:* DENSE_RANK. [Solution](#answer-71)
- [ ] **Q72. Most expensive segment per ticket** — Select the most expensive segment for each ticket, breaking price ties by the smallest flight ID. Display 30 results.
  - *Hint:* ROW_NUMBER partition by ticket. [Solution](#answer-72)
- [ ] **Q73. Top three departures by country** — Rank airports by number of departures within each country. Return at most three airports per country, ties broken by airport_code.
  - *Hint:* CTE and ROW_NUMBER. [Solution](#answer-73)
- [ ] **Q74. Latest flight per route** — Get the latest scheduled flight for each route, breaking ties by flight_id.
  - *Hint:* DISTINCT ON. [Solution](#answer-74)
- [ ] **Q75. Running booking revenue** — Compute daily UTC booked value and cumulative booked value over the entire dataset.
  - *Hint:* SUM() OVER; aggregate first. [Solution](#answer-75)
- [ ] **Q76. Month-over-month change** — Compute booked value per UTC calendar month, previous observed month's value and percentage change, returning NULL for first month or zero prior amount.
  - *Hint:* LAG and NULLIF. [Solution](#answer-76)
- [ ] **Q77. Seven-day rolling bookings** — Build a complete UTC calendar for October 2025, including zero-booking days, then calculate a trailing seven-day average of daily booked value within that month (partial first week).
  - *Hint:* generate_series, LEFT JOIN, window frame. [Solution](#answer-77)
- [ ] **Q78. Gap between route flights** — For each flight, calculate the scheduled-time gap since the previous flight of the same route. Return 30 with gaps.
  - *Hint:* LAG timestamp. [Solution](#answer-78)
- [ ] **Q79. Next segment waiting time** — For each ticket calculate scheduled connection time from one segment's arrival to its next segment's departure; show 30 connections.
  - *Hint:* LEAD with ticket partition. [Solution](#answer-79)
- [ ] **Q80. Fare price percentile** — For each class, calculate median and 90th-percentile segment prices.
  - *Hint:* PERCENTILE_CONT. [Solution](#answer-80)
- [ ] **Q81. Price quartiles** — Split segments of each fare class into four price groups and summarize each bucket's count, min and max price.
  - *Hint:* NTILE(4). [Solution](#answer-81)
- [ ] **Q82. Price relative to class average** — For 30 expensive segments, compare each price with the average of its own fare class (include average and percentage difference).
  - *Hint:* Window AVG; numeric math. [Solution](#answer-82)
- [ ] **Q83. Class share of segment value** — Calculate each class's share of all segment sales by value.
  - *Hint:* Aggregate in CTE, SUM() OVER. [Solution](#answer-83)
- [ ] **Q84. Booking amount reconciliation** — Find up to 30 bookings where the stored total differs from the sum of all associated segment prices (including bookings without segments).
  - *Hint:* Pre-aggregate at book_ref; LEFT JOIN. [Solution](#answer-84)
- [ ] **Q85. Flight load factor** — Estimate sold capacity percentage for 30 flights using sold segment count and seats for the flight's applicable airplane. Show only arrived flights.
  - *Hint:* Separate aggregates and temporal join. [Solution](#answer-85)
- [ ] **Q86. Boarded vs sold capacity** — For 30 arrived flights compare sold segments and passengers with a boarding pass; compute pass issuance percentage (not proof of actual travel).
  - *Hint:* Pre-aggregate separately. [Solution](#answer-86)
- [ ] **Q87. Invalid seat assignments** — Find boarding passes for seats that do not exist in the applicable airplane configuration. Return up to 30 rows; zero rows is valid.
  - *Hint:* Temporal join + anti-join. [Solution](#answer-87)
- [ ] **Q88. Seat class mismatch audit** — Find boarding passes assigned to an existing seat whose fare class differs from the segment. Return up to 30; no mismatches is valid.
  - *Hint:* Composite key, temporal join. [Solution](#answer-88)
- [ ] **Q89. Route version audit** — Find any flights that have zero or multiple matching route versions at scheduled departure. Return up to 30.
  - *Hint:* LEFT JOIN temporal condition, HAVING. [Solution](#answer-89)
- [ ] **Q90. Overlap between route periods** — Find pairs of distinct validity periods for the same route that overlap. Zero rows is expected when exclusion constraints work.
  - *Hint:* Self join, range overlaps &&. [Solution](#answer-90)
- [ ] **Q91. First and final leg of a ticket** — For 30 tickets, find the initial departure airport and final arrival airport in chronological order.
  - *Hint:* FIRST_VALUE, LAST_VALUE with full frame. [Solution](#answer-91)
- [ ] **Q92. Round-trip passengers** — Return 30 booking/passenger pairs with both outbound and return tickets and total ticket count.
  - *Hint:* Conditional aggregation, HAVING. [Solution](#answer-92)
- [ ] **Q93. Passenger travel timeline** — Find up to 30 pairs of overlapping scheduled flights for a passenger among flights departing from October 1 through October 7, 2025 UTC. Include both flight IDs, and do not compare a flight with itself.
  - *Hint:* Self join on passenger and overlapping time intervals. [Solution](#answer-93)
- [ ] **Q94. Route graph: two-leg trips** — Choose the first alphabetic departure airport with routes valid at the snapshot and find up to 50 possible two-leg paths without returning to the origin or repeating an airport. No timing feasibility assumed.
  - *Hint:* CTE and self-join of route graph. [Solution](#answer-94)
- [ ] **Q95. Recursive route reachability** — From the first alphabetic departure airport with active routes, find reachable airports within three hops; show minimum hops, avoiding cycles.
  - *Hint:* WITH RECURSIVE, array path. [Solution](#answer-95)
- [ ] **Q96. Scheduled departures by local hour** — Find flight counts by departure airport's local hour of day for flights scheduled during October 2025 UTC. Use timetable's local timestamp.
  - *Hint:* EXTRACT(HOUR), UTC filter. [Solution](#answer-96)
- [ ] **Q97. Daily and monthly subtotals** — Report October 2025 UTC booking value by day plus grand total in the same output.
  - *Hint:* GROUPING SETS, GROUPING(). [Solution](#answer-97)
- [ ] **Q98. Keyset pagination** — Fetch the next 30 flights after the 100th flight ordered by flight_id, without using OFFSET for the next page. Derive the cursor from a bounded initial page.
  - *Hint:* CTE, MAX cursor, index-friendly WHERE. [Solution](#answer-98)
- [ ] **Q99. Database index inventory** — List indexes on tables in the bookings schema, including table name, index name and definition. Inspect which indexes cover joins and filters.
  - *Hint:* pg_indexes system view. [Solution](#answer-99)
- [ ] **Q100. Airline KPI report** — Create one row per UTC departure month showing scheduled flight records, cancellations, sold segments, total segment value and average positive departure delay in minutes. Preserve flights with zero sales and do not duplicate flight counts. Booked segment value is not realized revenue.
  - *Hint:* Aggregate segments by flight before joining; FILTER and date_trunc. [Solution](#answer-100)

---

## Part 2 — SQL answer key

Each solution is standalone and schema-qualified. Try the question first; then paste the corresponding SQL into your editor. Empty results can be correct (particularly for data-quality audits). All queries were tested for SQL validity and execution against a small PostgreSQL-compatible fixture using the documented schema; the full 1-year database was not available for performance or result-count validation.

### Easy solutions

#### Answer 01

**Explore aircraft**

```sql
SELECT * FROM bookings.airplanes;
```

#### Answer 02

**Column projection**

```sql
SELECT airplane_code, model
FROM bookings.airplanes ORDER BY airplane_code;
```

#### Answer 03

**Long-range airplanes**

```sql
SELECT airplane_code, model, range FROM bookings.airplanes
WHERE range > 6000 ORDER BY range DESC;
```

#### Answer 04

**Fast and long range**

```sql
SELECT model, speed, range FROM bookings.airplanes
WHERE speed >= 800 AND range >= 5000;
```

#### Answer 05

**Range band**

```sql
SELECT model, range FROM bookings.airplanes
WHERE range BETWEEN 3000 AND 7000 ORDER BY range;
```

#### Answer 06

**Search by model**

```sql
SELECT airplane_code, model FROM bookings.airplanes
WHERE model ILIKE '%Boeing%';
```

#### Answer 07

**Top five airplanes**

```sql
SELECT airplane_code, model, range FROM bookings.airplanes
ORDER BY range DESC, airplane_code LIMIT 5;
```

#### Answer 08

**All airport countries**

```sql
SELECT DISTINCT country FROM bookings.airports ORDER BY country;
```

#### Answer 09

**Airport directory**

```sql
SELECT airport_code, airport_name, city, country
FROM bookings.airports ORDER BY country, city, airport_code LIMIT 20;
```

#### Answer 10

**Flight statuses**

```sql
SELECT DISTINCT status FROM bookings.flights ORDER BY status;
```

#### Answer 11

**Scheduled flights**

```sql
SELECT flight_id, route_no, scheduled_departure
FROM bookings.flights WHERE status = 'Scheduled'
ORDER BY scheduled_departure, flight_id LIMIT 20;
```

#### Answer 12

**Two flight states**

```sql
SELECT flight_id, route_no, status FROM bookings.flights
WHERE status IN ('Delayed', 'Cancelled') ORDER BY flight_id LIMIT 30;
```

#### Answer 13

**Missing departures**

```sql
SELECT flight_id, route_no, status FROM bookings.flights
WHERE actual_departure IS NULL ORDER BY flight_id LIMIT 25;
```

#### Answer 14

**Finished flights**

```sql
SELECT flight_id, actual_departure, actual_arrival FROM bookings.flights
WHERE actual_departure IS NOT NULL AND actual_arrival IS NOT NULL
ORDER BY flight_id LIMIT 25;
```

#### Answer 15

**Booking amount filter**

```sql
SELECT book_ref, book_date, total_amount FROM bookings.bookings
WHERE total_amount >= 100000 ORDER BY total_amount DESC, book_ref LIMIT 20;
```

#### Answer 16

**Booking time range**

```sql
SELECT book_ref, book_date, total_amount FROM bookings.bookings
WHERE book_date >= TIMESTAMPTZ '2025-10-01 00:00:00+00'
  AND book_date < TIMESTAMPTZ '2025-11-01 00:00:00+00'
ORDER BY book_date, book_ref LIMIT 20;
```

#### Answer 17

**Economy seats**

```sql
SELECT airplane_code, seat_no FROM bookings.seats
WHERE fare_conditions = 'Economy' ORDER BY airplane_code, seat_no LIMIT 30;
```

#### Answer 18

**Premium segments**

```sql
SELECT ticket_no, flight_id, fare_conditions, price FROM bookings.segments
WHERE fare_conditions IN ('Business', 'Comfort') AND price > 20000
ORDER BY price DESC, ticket_no, flight_id LIMIT 20;
```

#### Answer 19

**Return tickets**

```sql
SELECT ticket_no, book_ref, passenger_name FROM bookings.tickets
WHERE outbound = false ORDER BY ticket_no LIMIT 20;
```

#### Answer 20

**Passenger name search**

```sql
SELECT ticket_no, passenger_name FROM bookings.tickets
WHERE passenger_name ILIKE 'Alex%' ORDER BY ticket_no LIMIT 20;
```

#### Answer 21

**Pagination**

```sql
SELECT airport_code, airport_name FROM bookings.airports
ORDER BY airport_code LIMIT 20 OFFSET 20;
```

#### Answer 22

**Total airplane models**

```sql
SELECT COUNT(*) AS models FROM bookings.airplanes;
```

#### Answer 23

**Airport country count**

```sql
SELECT COUNT(DISTINCT country) AS countries FROM bookings.airports;
```

#### Answer 24

**Flight count per status**

```sql
SELECT status, COUNT(*) AS flight_count FROM bookings.flights
GROUP BY status ORDER BY flight_count DESC, status;
```

#### Answer 25

**Range statistics**

```sql
SELECT MIN(range) AS min_km, MAX(range) AS max_km,
       ROUND(AVG(range), 2) AS avg_km FROM bookings.airplanes;
```

#### Answer 26

**Total booked value**

```sql
SELECT SUM(total_amount) AS booked_value FROM bookings.bookings;
```

#### Answer 27

**Seats by class**

```sql
SELECT fare_conditions, COUNT(*) AS seats FROM bookings.seats
GROUP BY fare_conditions ORDER BY seats DESC;
```

#### Answer 28

**Cities with many airports**

```sql
SELECT country, city, COUNT(*) AS airport_count FROM bookings.airports
GROUP BY country, city HAVING COUNT(*) >= 2
ORDER BY airport_count DESC, country, city;
```

#### Answer 29

**Calculate scheduled duration**

```sql
SELECT flight_id, route_no,
       EXTRACT(EPOCH FROM scheduled_arrival - scheduled_departure)/60 AS scheduled_minutes
FROM bookings.flights ORDER BY flight_id LIMIT 30;
```

#### Answer 30

**Categorize aircraft range**

```sql
SELECT model, range,
       CASE WHEN range < 3000 THEN 'Short-range'
            WHEN range < 7000 THEN 'Medium-range'
            ELSE 'Long-range' END AS category
FROM bookings.airplanes ORDER BY range;
```

### Medium solutions

#### Answer 31

**Airplane cabin capacity**

```sql
SELECT a.airplane_code, a.model, COUNT(s.seat_no) AS capacity
FROM bookings.airplanes a LEFT JOIN bookings.seats s USING (airplane_code)
GROUP BY a.airplane_code, a.model ORDER BY capacity DESC, a.airplane_code;
```

#### Answer 32

**Seat class capacity**

```sql
SELECT a.airplane_code, a.model, s.fare_conditions, COUNT(*) AS seats
FROM bookings.airplanes a JOIN bookings.seats s USING (airplane_code)
GROUP BY a.airplane_code, a.model, s.fare_conditions
ORDER BY a.airplane_code, s.fare_conditions;
```

#### Answer 33

**Route airport names**

```sql
SELECT DISTINCT r.route_no, d.airport_name AS departure, a.airport_name AS arrival
FROM bookings.routes r
JOIN bookings.airports d ON d.airport_code = r.departure_airport
JOIN bookings.airports a ON a.airport_code = r.arrival_airport
ORDER BY r.route_no, departure, arrival LIMIT 30;
```

#### Answer 34

**Timetable with aircraft**

```sql
SELECT f.flight_id, f.route_no, f.departure_airport, f.arrival_airport, a.model
FROM bookings.timetable f JOIN bookings.airplanes a USING (airplane_code)
ORDER BY f.flight_id LIMIT 30;
```

#### Answer 35

**Booking-ticket details**

```sql
SELECT t.ticket_no, t.passenger_name, b.book_date, b.total_amount
FROM bookings.tickets t JOIN bookings.bookings b USING (book_ref)
ORDER BY t.ticket_no LIMIT 30;
```

#### Answer 36

**Passengers per booking**

```sql
SELECT book_ref, COUNT(DISTINCT passenger_id) AS passengers
FROM bookings.tickets GROUP BY book_ref
ORDER BY passengers DESC, book_ref LIMIT 20;
```

#### Answer 37

**Multileg tickets**

```sql
SELECT ticket_no, COUNT(*) AS legs FROM bookings.segments
GROUP BY ticket_no HAVING COUNT(*) >= 2 ORDER BY legs DESC, ticket_no LIMIT 30;
```

#### Answer 38

**Ticket cost**

```sql
SELECT ticket_no, SUM(price) AS ticket_cost FROM bookings.segments
GROUP BY ticket_no ORDER BY ticket_cost DESC, ticket_no LIMIT 20;
```

#### Answer 39

**Segment details**

```sql
SELECT s.ticket_no, t.passenger_name, f.route_no, s.fare_conditions, s.price
FROM bookings.segments s JOIN bookings.tickets t USING (ticket_no)
JOIN bookings.flights f USING (flight_id)
ORDER BY s.ticket_no, s.flight_id LIMIT 30;
```

#### Answer 40

**Seat assignment**

```sql
SELECT b.flight_id, b.ticket_no, t.passenger_name, b.seat_no
FROM bookings.boarding_passes b JOIN bookings.tickets t USING (ticket_no)
ORDER BY b.flight_id, b.boarding_no, b.ticket_no LIMIT 30;
```

#### Answer 41

**Boarding pass and fare**

```sql
SELECT b.ticket_no, b.flight_id, b.seat_no, s.fare_conditions, s.price
FROM bookings.boarding_passes b
JOIN bookings.segments s USING (ticket_no, flight_id)
ORDER BY b.flight_id, b.boarding_no, b.ticket_no LIMIT 30;
```

#### Answer 42

**Segments without boarding pass**

```sql
SELECT s.ticket_no, s.flight_id, s.fare_conditions
FROM bookings.segments s LEFT JOIN bookings.boarding_passes b USING (ticket_no, flight_id)
WHERE b.ticket_no IS NULL ORDER BY s.ticket_no, s.flight_id LIMIT 30;
```

#### Answer 43

**Flights with no segments**

```sql
SELECT f.flight_id, f.route_no, f.status FROM bookings.flights f
WHERE NOT EXISTS (SELECT 1 FROM bookings.segments s WHERE s.flight_id = f.flight_id)
ORDER BY f.flight_id LIMIT 30;
```

#### Answer 44

**Price by fare class**

```sql
SELECT fare_conditions, COUNT(*) AS segments,
       SUM(price) AS total_price, ROUND(AVG(price), 2) AS avg_price
FROM bookings.segments GROUP BY fare_conditions ORDER BY total_price DESC;
```

#### Answer 45

**Bookings above average**

```sql
SELECT book_ref, total_amount FROM bookings.bookings
WHERE total_amount > (SELECT AVG(total_amount) FROM bookings.bookings)
ORDER BY total_amount DESC, book_ref LIMIT 25;
```

#### Answer 46

**Monthly booking sales**

```sql
SELECT date_trunc('month', book_date AT TIME ZONE 'UTC')::date AS month,
       COUNT(*) AS bookings, SUM(total_amount) AS booked_value
FROM bookings.bookings GROUP BY 1 ORDER BY 1;
```

#### Answer 47

**Daily flight traffic**

```sql
SELECT (scheduled_departure AT TIME ZONE 'UTC')::date AS day, COUNT(*) AS flights
FROM bookings.flights
WHERE scheduled_departure >= TIMESTAMPTZ '2025-10-01 00:00:00+00'
  AND scheduled_departure < TIMESTAMPTZ '2025-11-01 00:00:00+00'
GROUP BY 1 ORDER BY 1;
```

#### Answer 48

**Actual departure delay**

```sql
SELECT flight_id, route_no, actual_departure - scheduled_departure AS delay
FROM bookings.flights WHERE actual_departure - scheduled_departure > INTERVAL '1 hour'
ORDER BY delay DESC, flight_id LIMIT 30;
```

#### Answer 49

**Average arrival delay**

```sql
SELECT route_no,
       ROUND(AVG(EXTRACT(EPOCH FROM actual_arrival - scheduled_arrival)/60), 2) AS avg_delay_minutes
FROM bookings.flights WHERE actual_arrival IS NOT NULL
GROUP BY route_no ORDER BY avg_delay_minutes DESC, route_no LIMIT 30;
```

#### Answer 50

**Delay status classification**

```sql
SELECT flight_id, actual_departure - scheduled_departure AS delay,
       CASE WHEN actual_departure > scheduled_departure + INTERVAL '15 minutes'
                 THEN 'Late' ELSE 'Within threshold' END AS category
FROM bookings.flights WHERE actual_departure IS NOT NULL ORDER BY flight_id LIMIT 30;
```

#### Answer 51

**Cancellation percentage**

```sql
SELECT route_no, COUNT(*) AS flights,
       COUNT(*) FILTER (WHERE status = 'Cancelled') AS cancelled,
       ROUND(100.0 * COUNT(*) FILTER (WHERE status = 'Cancelled') / COUNT(*), 2) AS cancelled_pct
FROM bookings.flights GROUP BY route_no ORDER BY cancelled_pct DESC, route_no LIMIT 20;
```

#### Answer 52

**Airport departure traffic**

```sql
SELECT a.airport_code, a.airport_name, COUNT(f.flight_id) AS departures
FROM bookings.airports a LEFT JOIN bookings.timetable f ON f.departure_airport = a.airport_code
GROUP BY a.airport_code, a.airport_name ORDER BY departures DESC, a.airport_code;
```

#### Answer 53

**Airport destination diversity**

```sql
SELECT departure_airport, COUNT(DISTINCT arrival_airport) AS destinations
FROM bookings.routes GROUP BY departure_airport
ORDER BY destinations DESC, departure_airport LIMIT 20;
```

#### Answer 54

**Domestic vs international**

```sql
WITH pairs AS (SELECT DISTINCT departure_airport, arrival_airport FROM bookings.routes)
SELECT CASE WHEN d.country = a.country THEN 'Domestic' ELSE 'International' END AS kind,
       COUNT(*) AS airport_pairs
FROM pairs p JOIN bookings.airports d ON d.airport_code = p.departure_airport
JOIN bookings.airports a ON a.airport_code = p.arrival_airport GROUP BY 1;
```

#### Answer 55

**Airports used in either direction**

```sql
SELECT departure_airport AS airport_code FROM bookings.routes
UNION
SELECT arrival_airport FROM bookings.routes
ORDER BY airport_code;
```

#### Answer 56

**Only departure airports**

```sql
SELECT departure_airport AS airport_code FROM bookings.routes
EXCEPT
SELECT arrival_airport FROM bookings.routes
ORDER BY airport_code;
```

#### Answer 57

**Airplane model translations**

```sql
SELECT airplane_code, model->>'en' AS model_en, model->>'ru' AS model_ru
FROM bookings.airplanes_data ORDER BY airplane_code;
```

#### Answer 58

**Airports JSON key existence**

```sql
SELECT airport_code, city->>'en' AS city_en, country->>'en' AS country_en
FROM bookings.airports_data WHERE city ? 'en' ORDER BY airport_code LIMIT 30;
```

#### Answer 59

**Weekend routes**

```sql
SELECT route_no, validity, days_of_week FROM bookings.routes
WHERE days_of_week && ARRAY[6,7] ORDER BY route_no, lower(validity) LIMIT 30;
```

#### Answer 60

**Everyday routes**

```sql
SELECT DISTINCT route_no FROM bookings.routes
WHERE days_of_week @> ARRAY[1,2,3,4,5,6,7] ORDER BY route_no LIMIT 50;
```

#### Answer 61

**Route validity on date**

```sql
SELECT route_no, departure_airport, arrival_airport, airplane_code
FROM bookings.routes WHERE validity @> TIMESTAMPTZ '2025-11-01 00:00:00+00'
ORDER BY route_no LIMIT 50;
```

#### Answer 62

**Correct route version**

```sql
SELECT f.flight_id, f.route_no, f.scheduled_departure, r.airplane_code
FROM bookings.flights f JOIN bookings.routes r
  ON r.route_no = f.route_no AND r.validity @> f.scheduled_departure
ORDER BY f.flight_id LIMIT 30;
```

#### Answer 63

**Upcoming flights in the snapshot**

```sql
SELECT flight_id, route_no, scheduled_departure FROM bookings.flights
WHERE scheduled_departure >= bookings.now() AND status = 'Scheduled'
ORDER BY scheduled_departure, flight_id LIMIT 30;
```

#### Answer 64

**First name extraction**

```sql
SELECT ticket_no, passenger_name, split_part(passenger_name, ' ', 1) AS first_name
FROM bookings.tickets ORDER BY ticket_no LIMIT 30;
```

#### Answer 65

**Booking lead time**

```sql
SELECT s.ticket_no, s.flight_id,
       ROUND(EXTRACT(EPOCH FROM f.scheduled_departure - b.book_date)/3600, 2) AS lead_hours
FROM bookings.segments s JOIN bookings.tickets t USING (ticket_no)
JOIN bookings.bookings b USING (book_ref)
JOIN bookings.flights f USING (flight_id)
ORDER BY s.ticket_no, s.flight_id LIMIT 30;
```

#### Answer 66

**Fare-class pivot**

```sql
SELECT airplane_code,
       COUNT(*) FILTER (WHERE fare_conditions='Economy') AS economy,
       COUNT(*) FILTER (WHERE fare_conditions='Comfort') AS comfort,
       COUNT(*) FILTER (WHERE fare_conditions='Business') AS business
FROM bookings.seats GROUP BY airplane_code ORDER BY airplane_code;
```

#### Answer 67

**Flight sales summary**

```sql
SELECT f.flight_id, f.route_no, COUNT(s.ticket_no) AS sold_segments, SUM(s.price) AS sold_value
FROM bookings.flights f JOIN bookings.segments s USING (flight_id)
GROUP BY f.flight_id, f.route_no ORDER BY sold_value DESC, f.flight_id LIMIT 20;
```

#### Answer 68

**Zero-filled sales**

```sql
SELECT f.flight_id, f.route_no, COALESCE(SUM(s.price), 0) AS sold_value
FROM bookings.flights f LEFT JOIN bookings.segments s USING (flight_id)
GROUP BY f.flight_id, f.route_no ORDER BY f.flight_id LIMIT 30;
```

#### Answer 69

**Repeated passengers**

```sql
SELECT passenger_id, MIN(passenger_name) AS passenger_name, COUNT(DISTINCT book_ref) AS bookings
FROM bookings.tickets GROUP BY passenger_id HAVING COUNT(DISTINCT book_ref) >= 3
ORDER BY bookings DESC, passenger_id LIMIT 20;
```

#### Answer 70

**JSON array of seats**

```sql
SELECT airplane_code, fare_conditions, jsonb_agg(seat_no ORDER BY seat_no) AS seat_numbers
FROM bookings.seats GROUP BY airplane_code, fare_conditions ORDER BY airplane_code, fare_conditions;
```

### Hard solutions

#### Answer 71

**Third most expensive booking amount**

```sql
WITH amounts AS (
  SELECT DISTINCT total_amount FROM bookings.bookings
), ranked AS (
  SELECT total_amount, DENSE_RANK() OVER (ORDER BY total_amount DESC) AS r FROM amounts
)
SELECT b.book_ref, b.total_amount FROM bookings.bookings b JOIN ranked r USING (total_amount)
WHERE r.r = 3 ORDER BY b.book_ref LIMIT 30;
```

#### Answer 72

**Most expensive segment per ticket**

```sql
WITH ranked AS (
  SELECT ticket_no, flight_id, fare_conditions, price,
         ROW_NUMBER() OVER (PARTITION BY ticket_no ORDER BY price DESC, flight_id) AS rn
  FROM bookings.segments
)
SELECT ticket_no, flight_id, fare_conditions, price FROM ranked
WHERE rn = 1 ORDER BY ticket_no LIMIT 30;
```

#### Answer 73

**Top three departures by country**

```sql
WITH counts AS (
  SELECT a.country, a.airport_code, COUNT(f.flight_id) AS departures
  FROM bookings.airports a LEFT JOIN bookings.timetable f ON f.departure_airport = a.airport_code
  GROUP BY a.country, a.airport_code
), ranked AS (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY country ORDER BY departures DESC, airport_code) AS rn
  FROM counts
)
SELECT country, airport_code, departures, rn FROM ranked WHERE rn <= 3 ORDER BY country, rn;
```

#### Answer 74

**Latest flight per route**

```sql
SELECT DISTINCT ON (route_no) route_no, flight_id, scheduled_departure, status
FROM bookings.flights ORDER BY route_no, scheduled_departure DESC, flight_id DESC;
```

#### Answer 75

**Running booking revenue**

```sql
WITH daily AS (
  SELECT (book_date AT TIME ZONE 'UTC')::date AS day, SUM(total_amount) AS daily_value
  FROM bookings.bookings GROUP BY 1
)
SELECT day, daily_value,
       SUM(daily_value) OVER (ORDER BY day ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS cumulative_value
FROM daily ORDER BY day;
```

#### Answer 76

**Month-over-month change**

```sql
WITH monthly AS (
  SELECT date_trunc('month', book_date AT TIME ZONE 'UTC')::date AS month, SUM(total_amount) AS value
  FROM bookings.bookings GROUP BY 1
), compared AS (
  SELECT *, LAG(value) OVER (ORDER BY month) AS previous_value FROM monthly
)
SELECT month, value, previous_value,
       ROUND(100.0*(value-previous_value)/NULLIF(previous_value,0),2) AS change_pct
FROM compared ORDER BY month;
```

#### Answer 77

**Seven-day rolling bookings**

```sql
WITH days AS (
  SELECT d::date AS day FROM generate_series(TIMESTAMP '2025-10-01', TIMESTAMP '2025-10-31', INTERVAL '1 day') d
), daily AS (
  SELECT (book_date AT TIME ZONE 'UTC')::date AS day, SUM(total_amount) AS value
  FROM bookings.bookings WHERE book_date >= TIMESTAMPTZ '2025-10-01 00:00:00+00'
    AND book_date < TIMESTAMPTZ '2025-11-01 00:00:00+00' GROUP BY 1
)
SELECT days.day, COALESCE(daily.value,0) AS daily_value,
       ROUND(AVG(COALESCE(daily.value,0)) OVER (ORDER BY days.day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW),2) AS rolling_avg
FROM days LEFT JOIN daily USING (day) ORDER BY days.day;
```

#### Answer 78

**Gap between route flights**

```sql
WITH ordered AS (
  SELECT flight_id, route_no, scheduled_departure,
         LAG(scheduled_departure) OVER (PARTITION BY route_no ORDER BY scheduled_departure, flight_id) AS previous_departure
  FROM bookings.flights
)
SELECT flight_id, route_no, scheduled_departure - previous_departure AS gap
FROM ordered WHERE previous_departure IS NOT NULL ORDER BY route_no, scheduled_departure LIMIT 30;
```

#### Answer 79

**Next segment waiting time**

```sql
WITH chain AS (
  SELECT s.ticket_no, f.flight_id, f.scheduled_departure, f.scheduled_arrival,
         LEAD(f.scheduled_departure) OVER (PARTITION BY s.ticket_no ORDER BY f.scheduled_departure, f.flight_id) AS next_departure
  FROM bookings.segments s JOIN bookings.flights f USING (flight_id)
)
SELECT ticket_no, flight_id, next_departure - scheduled_arrival AS connection_time
FROM chain WHERE next_departure IS NOT NULL ORDER BY ticket_no, scheduled_departure LIMIT 30;
```

#### Answer 80

**Fare price percentile**

```sql
SELECT fare_conditions,
       ROUND(percentile_cont(0.5) WITHIN GROUP (ORDER BY price)::numeric,2) AS median_price,
       ROUND(percentile_cont(0.9) WITHIN GROUP (ORDER BY price)::numeric,2) AS p90_price
FROM bookings.segments GROUP BY fare_conditions ORDER BY fare_conditions;
```

#### Answer 81

**Price quartiles**

```sql
WITH bucketed AS (
  SELECT fare_conditions, price,
         NTILE(4) OVER (PARTITION BY fare_conditions ORDER BY price, ticket_no, flight_id) AS quartile
  FROM bookings.segments
)
SELECT fare_conditions, quartile, COUNT(*) AS segments, MIN(price), MAX(price)
FROM bucketed GROUP BY fare_conditions, quartile ORDER BY fare_conditions, quartile;
```

#### Answer 82

**Price relative to class average**

```sql
WITH compared AS (
  SELECT ticket_no, flight_id, fare_conditions, price,
         AVG(price) OVER (PARTITION BY fare_conditions) AS class_avg
  FROM bookings.segments
)
SELECT ticket_no, flight_id, fare_conditions, price, ROUND(class_avg,2) AS avg_price,
       ROUND(100.0*(price-class_avg)/NULLIF(class_avg,0),2) AS above_avg_pct
FROM compared ORDER BY price DESC, ticket_no, flight_id LIMIT 30;
```

#### Answer 83

**Class share of segment value**

```sql
WITH class_sales AS (
  SELECT fare_conditions, SUM(price) AS value FROM bookings.segments GROUP BY fare_conditions
)
SELECT fare_conditions, value, ROUND(100.0*value/NULLIF(SUM(value) OVER (),0),2) AS value_pct
FROM class_sales ORDER BY value DESC;
```

#### Answer 84

**Booking amount reconciliation**

```sql
WITH calculated AS (
  SELECT t.book_ref, SUM(s.price) AS calculated_amount
  FROM bookings.tickets t JOIN bookings.segments s USING (ticket_no) GROUP BY t.book_ref
)
SELECT b.book_ref, b.total_amount, COALESCE(c.calculated_amount,0) AS calculated_amount,
       b.total_amount-COALESCE(c.calculated_amount,0) AS difference
FROM bookings.bookings b LEFT JOIN calculated c USING (book_ref)
WHERE b.total_amount <> COALESCE(c.calculated_amount,0) ORDER BY b.book_ref LIMIT 30;
```

#### Answer 85

**Flight load factor**

```sql
WITH capacity AS (
  SELECT airplane_code, COUNT(*) AS seats FROM bookings.seats GROUP BY airplane_code
), sold AS (
  SELECT flight_id, COUNT(*) AS sold_seats FROM bookings.segments GROUP BY flight_id
)
SELECT f.flight_id, f.route_no, c.seats, COALESCE(s.sold_seats,0) AS sold_seats,
       ROUND(100.0*COALESCE(s.sold_seats,0)/NULLIF(c.seats,0),2) AS sold_pct
FROM bookings.flights f JOIN bookings.routes r ON r.route_no=f.route_no AND r.validity @> f.scheduled_departure
JOIN capacity c USING (airplane_code) LEFT JOIN sold s USING (flight_id)
WHERE f.status='Arrived' ORDER BY sold_pct DESC, f.flight_id LIMIT 30;
```

#### Answer 86

**Boarded vs sold capacity**

```sql
WITH sold AS (SELECT flight_id, COUNT(*) AS sold_count FROM bookings.segments GROUP BY flight_id),
passes AS (SELECT flight_id, COUNT(*) AS pass_count FROM bookings.boarding_passes GROUP BY flight_id)
SELECT f.flight_id, COALESCE(s.sold_count,0) AS sold_count, COALESCE(p.pass_count,0) AS pass_count,
       ROUND(100.0*COALESCE(p.pass_count,0)/NULLIF(s.sold_count,0),2) AS pass_pct
FROM bookings.flights f LEFT JOIN sold s USING (flight_id) LEFT JOIN passes p USING (flight_id)
WHERE f.status='Arrived' ORDER BY f.flight_id LIMIT 30;
```

#### Answer 87

**Invalid seat assignments**

```sql
SELECT b.flight_id, b.ticket_no, b.seat_no, r.airplane_code
FROM bookings.boarding_passes b JOIN bookings.flights f USING (flight_id)
JOIN bookings.routes r ON r.route_no=f.route_no AND r.validity @> f.scheduled_departure
LEFT JOIN bookings.seats s ON s.airplane_code=r.airplane_code AND s.seat_no=b.seat_no
WHERE s.seat_no IS NULL ORDER BY b.flight_id, b.ticket_no LIMIT 30;
```

#### Answer 88

**Seat class mismatch audit**

```sql
SELECT b.ticket_no, b.flight_id, b.seat_no, seg.fare_conditions AS purchased_class, s.fare_conditions AS seat_class
FROM bookings.boarding_passes b JOIN bookings.segments seg USING (ticket_no, flight_id)
JOIN bookings.flights f USING (flight_id)
JOIN bookings.routes r ON r.route_no=f.route_no AND r.validity @> f.scheduled_departure
JOIN bookings.seats s ON s.airplane_code=r.airplane_code AND s.seat_no=b.seat_no
WHERE seg.fare_conditions <> s.fare_conditions ORDER BY b.flight_id, b.ticket_no LIMIT 30;
```

#### Answer 89

**Route version audit**

```sql
SELECT f.flight_id, f.route_no, COUNT(r.route_no) AS matching_versions
FROM bookings.flights f LEFT JOIN bookings.routes r ON r.route_no=f.route_no AND r.validity @> f.scheduled_departure
GROUP BY f.flight_id, f.route_no HAVING COUNT(r.route_no) <> 1
ORDER BY f.flight_id LIMIT 30;
```

#### Answer 90

**Overlap between route periods**

```sql
SELECT a.route_no, a.validity AS period_a, b.validity AS period_b
FROM bookings.routes a JOIN bookings.routes b
 ON a.route_no=b.route_no AND a.validity < b.validity AND a.validity && b.validity
ORDER BY a.route_no LIMIT 30;
```

#### Answer 91

**First and final leg of a ticket**

```sql
WITH legs AS (
  SELECT s.ticket_no, f.flight_id,
    FIRST_VALUE(f.departure_airport) OVER w AS origin,
    LAST_VALUE(f.arrival_airport) OVER w AS destination,
    ROW_NUMBER() OVER (PARTITION BY s.ticket_no ORDER BY f.scheduled_departure, f.flight_id) AS rn
  FROM bookings.segments s JOIN bookings.timetable f USING (flight_id)
  WINDOW w AS (PARTITION BY s.ticket_no ORDER BY f.scheduled_departure, f.flight_id
              ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
)
SELECT ticket_no, origin, destination FROM legs WHERE rn=1 ORDER BY ticket_no LIMIT 30;
```

#### Answer 92

**Round-trip passengers**

```sql
SELECT book_ref, passenger_id, MIN(passenger_name) AS passenger_name, COUNT(*) AS tickets
FROM bookings.tickets GROUP BY book_ref, passenger_id
HAVING bool_or(outbound) AND bool_or(NOT outbound)
ORDER BY book_ref, passenger_id LIMIT 30;
```

#### Answer 93

**Passenger travel timeline**

```sql
WITH legs AS (
  SELECT DISTINCT t.passenger_id, f.flight_id, f.scheduled_departure, f.scheduled_arrival
  FROM bookings.tickets t JOIN bookings.segments s USING (ticket_no)
  JOIN bookings.flights f USING (flight_id)
  WHERE f.scheduled_departure >= TIMESTAMPTZ '2025-10-01 00:00:00+00'
    AND f.scheduled_departure < TIMESTAMPTZ '2025-10-08 00:00:00+00'
)
SELECT a.passenger_id, a.flight_id AS flight_a, b.flight_id AS flight_b
FROM legs a JOIN legs b ON a.passenger_id=b.passenger_id AND a.flight_id<b.flight_id
 AND a.scheduled_departure<b.scheduled_arrival AND b.scheduled_departure<a.scheduled_arrival
ORDER BY a.passenger_id, a.flight_id, b.flight_id LIMIT 30;
```

#### Answer 94

**Route graph: two-leg trips**

```sql
WITH edges AS (
  SELECT DISTINCT departure_airport AS origin, arrival_airport AS dest
  FROM bookings.routes WHERE validity @> bookings.now()
), start AS (SELECT MIN(origin) AS origin FROM edges)
SELECT DISTINCT a.origin, a.dest AS via, b.dest AS destination
FROM edges a JOIN edges b ON b.origin=a.dest JOIN start x ON x.origin=a.origin
WHERE a.origin<>a.dest AND a.origin<>b.dest AND a.dest<>b.dest
ORDER BY via, destination LIMIT 50;
```

#### Answer 95

**Recursive route reachability**

```sql
WITH RECURSIVE edges AS (
  SELECT DISTINCT departure_airport::text AS origin, arrival_airport::text AS dest
  FROM bookings.routes WHERE validity @> bookings.now()
), start AS (SELECT MIN(origin) AS origin FROM edges),
paths AS (
  SELECT origin AS airport, ARRAY[origin] AS path, 0 AS hops FROM start WHERE origin IS NOT NULL
  UNION ALL
  SELECT e.dest, p.path || e.dest, p.hops+1 FROM paths p JOIN edges e ON e.origin=p.airport
  WHERE p.hops<3 AND NOT e.dest=ANY(p.path)
)
SELECT airport, MIN(hops) AS min_hops FROM paths WHERE hops>0 GROUP BY airport
ORDER BY min_hops, airport LIMIT 100;
```

#### Answer 96

**Scheduled departures by local hour**

```sql
SELECT EXTRACT(HOUR FROM scheduled_departure_local)::int AS local_hour, COUNT(*) AS flights
FROM bookings.timetable WHERE scheduled_departure >= TIMESTAMPTZ '2025-10-01 00:00:00+00'
 AND scheduled_departure < TIMESTAMPTZ '2025-11-01 00:00:00+00'
GROUP BY 1 ORDER BY 1;
```

#### Answer 97

**Daily and monthly subtotals**

```sql
SELECT (book_date AT TIME ZONE 'UTC')::date AS day,
       CASE WHEN GROUPING((book_date AT TIME ZONE 'UTC')::date)=1 THEN 'Month total' ELSE 'Daily' END AS level,
       COUNT(*) AS bookings, SUM(total_amount) AS value
FROM bookings.bookings
WHERE book_date >= TIMESTAMPTZ '2025-10-01 00:00:00+00'
 AND book_date < TIMESTAMPTZ '2025-11-01 00:00:00+00'
GROUP BY GROUPING SETS (((book_date AT TIME ZONE 'UTC')::date), ())
ORDER BY day NULLS LAST;
```

#### Answer 98

**Keyset pagination**

```sql
WITH first_page AS (
  SELECT flight_id FROM bookings.flights ORDER BY flight_id LIMIT 100
), cursor_id AS (
  SELECT MAX(flight_id) AS last_id FROM first_page
)
SELECT flight_id, route_no, status FROM bookings.flights
WHERE flight_id > (SELECT last_id FROM cursor_id) ORDER BY flight_id LIMIT 30;
```

#### Answer 99

**Database index inventory**

```sql
SELECT tablename, indexname, indexdef FROM pg_catalog.pg_indexes
WHERE schemaname='bookings' ORDER BY tablename, indexname;
```

#### Answer 100

**Airline KPI report**

```sql
WITH sales AS (
  SELECT flight_id, COUNT(*) AS sold_segments, SUM(price) AS sold_value
  FROM bookings.segments GROUP BY flight_id
)
SELECT date_trunc('month', f.scheduled_departure AT TIME ZONE 'UTC')::date AS month,
       COUNT(*) AS flight_records,
       COUNT(*) FILTER (WHERE f.status='Cancelled') AS cancelled,
       COALESCE(SUM(s.sold_segments),0) AS sold_segments,
       COALESCE(SUM(s.sold_value),0) AS booked_segment_value,
       ROUND(AVG(EXTRACT(EPOCH FROM f.actual_departure-f.scheduled_departure)/60)
             FILTER (WHERE f.actual_departure>f.scheduled_departure),2) AS avg_positive_delay_minutes
FROM bookings.flights f LEFT JOIN sales s USING (flight_id)
GROUP BY 1 ORDER BY 1;
```

---

## Reference

Schema and table names checked against the [Postgres Professional demonstration database (September 2025)](https://postgrespro.com/community/demodb) and its [schema objects documentation](https://postgrespro.com/docs/postgrespro/current/demodb-schema-objects.html). Exercises and SQL solutions are original practice material.