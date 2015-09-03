## Database Design 

![Database Diagram](https://github.com/gabrielle27/support-hero-scheduler/blob/master/app/assets/images/database_design.png)

The application has 5 models.  Many of the requirements are represented in the model validations.

## Employee

Represents a table containing employees.  
- name is required and must be unique
- an employee may have many schedules (days they are on duty)
- an employee may have many conflicts (days that are un-doable)
- an employee man have many outgoing swap requests (dates they have requested to swap with another employee). 
- an employee may have many incoming swap requests (dates another employee has requested to swap with them)
- outgoing and incoming swap requests are linked to employee through the schedule model.

## Schedule

Associates an employee with a support date.  

- a schedule is required to have an employee
- a schedule is required to have a valid support date
- the support date must be unique (2 employees can't be scheduled to be support hero on the same day)
- the support date must be a workday (weekends and holidays are not workdays)
- the employee must be available (they cannot be scheduled on a day they have a conflict) 
- may have many outgoing swap requests
- may have many incoming swap requests 

## Conflict

Associates employees with dates that are undoable

- must have an employee
- must have a valid support date
- only allows one conflict per employee
- when creating the conflict, the employee must be scheduled to work on that day, unless the conflict is marked as accommodated. This is necessary to prevent employees from adding conflicts on days they are not scheduled to work.  But it still allows us to save the conflict once we have rearranged the schedule to accommodate the conflict.  

## SwapRequest

- belongs to a source schedule (the support day that the requester is scheduled to work)
- belongs to a target schedule (the support day that the requester desires to work)
- validates that the employees associated with the source and target schedules are unique (so that an employee cannot attempt to swap days with themselves)
- validates the uniqueness of the source/target combination (so that an employee cannot create multiple swap requests for the same 2 support days)

## Holiday

Designates California State Holidays

- requires a valid date
- requires a Holiday name
- validates that 2 holidays don't fall on the same day. For the purpose of the application there is no need to store multiple holidays that fall on the same day.

