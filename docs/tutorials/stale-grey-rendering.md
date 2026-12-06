# Stale grey rendering: tutorial outline

## 1. What is a stale report?
A stale report is a report that is old. Nobody has updated it for more than 7 days, so we can't be sure it is still true.

For example, someone says the bin at Ngousso is full. A week later nobody has checked it. Maybe the truck already came. If the map still shows it in red, the operator may send a truck for nothing.

That is why old reports are shown in grey on the map. Grey means: we don't know the real situation now.
## 2. Why a stale marker turns grey
A marker's colour tells the operator how full a bin is. Red means the bin is almost full, so a truck is needed.

But a colour is only true on the day it was reported. After 7 days, nobody knows if the bin is still full or already emptied. So the map must not keep showing red. It changes the marker to grey to say: this information is old, do not trust it.
## 3. The rule: no report for more than 7 days
The rule is simple. If a waste location has no new report for more than 7 days, it is called stale.

For example, a report is made on Monday. If nobody updates it before the next Monday, the marker turns grey.

Any new report on that place starts the 7 days again.
## 4. The grey style (#9E9E9E, 50% opacity)
The stale marker has its own style in the project palette. The colour is grey, the code is #9E9E9E, and the marker is 50% transparent.

The other colours show how full the bin is: green, amber, orange, red and purple. Grey is different, because it does not say how full the bin is. It says the report is too old.

The palette is kept in one file, services/map/style/palette.json. If someone wants to change a colour, the project asks for a written decision (an ADR) first.
## 5. How the map decides (depends on Feature 23)
## 6. Accessibility: not only colour
## 7. Try it yourself
## 8. Common mistakes
## 9. Summary
