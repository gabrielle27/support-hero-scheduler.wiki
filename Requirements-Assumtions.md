## Glossary

- Support Hero: Employee on duty for a specific day

- Weekends: Saturday/Sunday

- Day: Time spanning 12:00am - 11:59pm in PST

- Holidays: California State Holidays as listed: http://publicholidays.us/ca/

- Conflict: Undoable day

## Requirements

- Weekends and Holidays do not require a Support Hero

## Features

- Display the support support hero for the current day

- Display the schedule for a specific employee showing the days they are on duty

- Display the schedule for all employees, showing who is on support duty for all days

- Allow employees to mark one of their days on duty as un-doable

  - Re-arrange the schedule to accommodate this conflict

- Allow employees to swap one of their days on duty with another employee

## Assumptions

- An employee must be logged in to create a conflict

- An employee cannot create more than one conflict

- If the schedule cannot accommodate a specific employee's conflict, the system should not allow the conflict to be created

- Once a conflict has been created and the schedule has been rearranged to accommodate the conflict, the employee should never be scheduled for that date, even after subsequent reschedules

- An employee must be logged in to request swapping days with another employee

- An employee can't request to swap days, if either the existing support date, or the requested date are in the past

- An employee can't swap dates with themselves

- If an employee has received a swap request, they must be logged in to confirm it

- Seeding the database with Holidays from 2015/2016 is sufficient.  Future Holidays can be loaded as needed
