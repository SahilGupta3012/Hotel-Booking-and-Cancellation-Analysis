# Hotel-Booking-and-Cancellation-Analysis
A beginner-friendly data analysis project using python and pandas. It look at 119390 hotel bookings to find out which bookings get cancelled and how much booking is getting affected.

Key Findings:

Questions | Answers
---
Overall Cancellation rate -> 37.3% with duplicates and 27.7% without.

City vs Resort hotel -> City cancels more (41.9% vs 28% with duplicates ; 30.2% vs 23.7% without.

Does booking early matter? -> Yes 9.7% cancelled when booked 0-7 days ahead, 51% cancelled when booked 90+ days ahead(37% without duplicates)

Repeat guests -> Cancels much lesser than new guests.

Special requests -> 0 requests cancelled 48%; 1 or more requests cancelled 22% or less.

Booking value in cancelled bookings -> About 39%(33% without duplicates)

About the Duplicate rows.

26.9% of the rows are exact copies of other rows, and the data has no booking ID, so it is impossible to tell if they are mistakes or real bookings. Because they change some results a lot ( for example the Groups segment drops from 61% to 27% cancelled), every result is shown with and without duplicate values. 

What I Did:

- Loaded and checked the data (shape, missing values).
- Cleaned it: filled missing values, removed 827 impossible rows( 0 guests 0 nights negative or outlier prices.)
- Created new columns: total guests, total nights, estimated revenue, lead-time groups, months, datetime.
- Compared cancellation rates by hotel, lead time, deposit type, market segment, repeat guests and special requests.
- Estimated how much booking value sits in cancelled bookings.
- Made charts and wrote conclusions.

Recommendations:

> Add a reminder or reconfirmation step for bookings made 90+ days ahead.
> Plan a larger cancellation buffer for the City Hotel.
> Look after repeat guests, who are the most reliable.
> Ask the data owner about the duplicate rows and the odd non-refundable bookings before making any policy decisions.

Limitations:

* Duplicates could not be resolved , so results are a range.
* Revenue is an estimate(price per night * nights), and a cancelled booking is not always lost money.
* The results shows links not causes.
* Only two hotels from 2015 to 2017.

