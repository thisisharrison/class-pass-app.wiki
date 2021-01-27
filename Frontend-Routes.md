## Frontend Routes
+ `/`
    + `Splash`
+ `/login`
    + `SessionForm`
+ `/signup`
    + `SessionForm`
+ `/classes`
    + `FilterBar`
    + `ClassIndex`
        + `ClassIndexItem`
            + `ScheduleIndex`
                + `ScheduleIndexItem`
+ `/users/:userId`
    + `ProfileComponent`
    + `ClassIndex` (only if admin, show future schedule)
        + `ClassIndexItem`
    + `BookingIndex` (comes from user)
        + `ClassIndexItem`
    + `SaveIndex` (comes from user)
        + `ClassIndexItem` 
+ `/classes/new`
    + `ClassForm`
+ `/classes/:classId/edit`
    + `ClassForm`
+ `/schedules/new`
    + `ClassDetail`
    + `ScheduleForm`
+ `/schedules/:scheduleId/edit`
    + `ClassDetail`
    + `ScheduleForm`
+ `/classes/:classId`
    + `ClassShow`
        + `ClassDetail`
        + `ScheduleIndex`
            + `ScheduleIndexItem`
        + `ReviewIndex`
            + `ReviewIndexItem`
+ `/reviews/new`
    + `ReviewForm`