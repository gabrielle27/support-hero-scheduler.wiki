## Database Design 

![Database Diagram](https://github.com/gabrielle27/support-hero-scheduler/blob/master/app/assets/images/database_design.png)

The application has 5 models.  Many of the requirements are represented in the model validations.

### Employee

Represents a table containing employees.  
- name is required and must be unique
- an employee may have many schedules (days they are on duty)
- an employee may have many conflicts (days that are un-doable)
- an employee man have many outgoing swap requests (dates they have requested to swap with another employee). 
- an employee may have many incoming swap requests (dates another employee has requested to swap with them)
- outgoing and incoming swap requests are linked to employee through the schedule model.

### Schedule

Associates an employee with a support date.  

- a schedule is required to have an employee
- a schedule is required to have a valid support date
- the support date must be unique (2 employees can't be scheduled to be support hero on the same day)
- the support date must be a workday (weekends and holidays are not workdays)
- the employee must be available (they cannot be scheduled on a day they have a conflict) 
- may have many outgoing swap requests
- may have many incoming swap requests 

### Conflict

Associates employees with dates that are undoable

- must have an employee
- must have a valid support date
- only allows one conflict per employee
- when creating the conflict, the employee must be scheduled to work on that day, unless the conflict is marked as accommodated. This is necessary to prevent employees from adding conflicts on days they are not scheduled to work.  But it still allows us to save the conflict once we have rearranged the schedule to accommodate the conflict.  

### SwapRequest

- belongs to a source schedule (the support day that the requester is scheduled to work)
- belongs to a target schedule (the support day that the requester desires to work)
- validates that the employees associated with the source and target schedules are unique (so that an employee cannot attempt to swap days with themselves)
- validates the uniqueness of the source/target combination (so that an employee cannot create multiple swap requests for the same 2 support days)

### Holiday

Designates California State Holidays

- requires a valid date
- requires a Holiday name
- validates that 2 holidays don't fall on the same day. For the purpose of the application there is no need to store multiple holidays that fall on the same day.

## Feature Logic

### Schedule

The schedule model has an class method to allow creating schedules from a list.  

### Rescheduling 

The schedule model has an class method to allow rescheduling around a conflict.  This uses the https://github.com/chikamichi/amb gem to implement a backtracking constraint satisfaction algorithm.  It attempts to create a list of associations from the employees and support dates such that no employees are scheduled to be support hero on a date that is un-doable. If no combination is found it returns a failing status.

## Swap Requests

The logic for swapping 2 support days is handled in the SwapRequest model.  When swapping 2 scheduled days, the 2 existing schedule objects are destroyed and replaced with new schedule objects.  This is in order to avoid unique constraint validation errors on the schedule model.  Once the new schedule objects have been saved, the swap request is no longer needed, so it is destroyed.  All of this is done inside of a transaction so that the database can be restored to the original state in case of an error.

## Date Logic

Date related logic is handled in the SupportDate model.  This includes determining if a date is a workday, and fetching the next sequential workday that does not have an employee assigned to Support Hero.

## UX

The view is handled by the FullCalendar plugin http://fullcalendar.io/.  The plugin allows multiple ajax feeds for event population, so Support Hero dates, Conflicts, Swap Requests and Holidays can easily be populated.  The events are refetched after ajax requests that change the schedule, including adding a conflict or confirming a swap request.

## Authentication

The current_user gem https://github.com/MitinPavel/current_user is used for authentication.  It's meant as a temporary authentication mechanism for the development phase of the project.  If this application were to be deployed in production mode it would be necessary to use an authentication solution with more security.  But this offers the ease of switching users quickly.