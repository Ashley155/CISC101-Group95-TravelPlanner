Module 3 — Feasibility & Guardrails
Apply these if/else checks to ensure plans remain realistic, safe, and adaptable. When a constraint fails, output a flag (e.g., invalid_budget, missing_data, constraint_conflict) along with a short explanatory phrase so the program does not stall.

0. General Error Flags
IF required user data is missing → flag missing_data and output: “Some details are missing. Please provide more information.”
IF budget < 0 → flag invalid_budget and output: “Budget cannot be negative.”
IF overlapping or contradictory constraints (e.g., “luxury trip under $100”) → flag constraint_conflict and output: “Preferences conflict. Please adjust constraints.”

1. Closed Venue
IF museum or park is closed on that day →
Suggest a similar indoor option nearby.
Provide a backup option in case the first suggestion is unavailable.
If no alternatives exist → flag venue_unavailable.

2. Over-Budget Meal
IF meal cost > user’s budget →
Switch to a cheaper restaurant of similar cuisine.
IF no compliant option exists → flag budget_too_small and output: “Budget too small for dining options.”

3. Too Far or Long Travel
IF transfer between activities > 25 min OR > 5 km →
Pick a closer alternative.
OR add a short transit hop (e.g., coffee stop, scenic walk).
If no feasible adjustment → flag distance_conflict.

4. Unsafe Weather Swap
IF unsafe weather conditions likely (rain, storm, extreme cold/heat, hurricane season) →
Replace outdoor activities with indoor alternatives.
Flag weather_conflict if no safe substitution is possible.

5. Time Overrun
IF total planned time > available hours →
Shorten lunch duration.
OR pick a nearer stop.
If still infeasible → flag time_conflict.

6. Mobility Needs
IF mobility limits noted →
Choose step-free, short-walk options.
Include rest breaks.
If no compliant itinerary exists → flag mobility_conflict.

7. Dietary Needs
IF user is vegan or has dietary constraints →
Ensure all meals comply.
Swap non-compliant restaurants with dietary-safe alternatives.
If no compliant option exists → flag diet_conflict.

8. Bookings
IF activity usually requires a ticket →
Add a reminder to book in advance.
Never simulate or auto-book.
If booking is essential and unavailable → flag booking_unavailable.
