## Frontend Routes
+ `/`
    + `Homepage`

+ `/account/login`
  + `Session`
    + `LoginFormContainer`
      + `SessionForm`
    + `SignUpFormContainer`
      + `SessionForm`

+ `/classes`
  + `SearchContainer`
    + `FilterForm`
    + `ClassIndexContainer`
      + `ClassIndexItem`
      + `SavesContainer`
        + `SavesToggle`

+ `/classes/:id`
  + `ClassShow`
    + `ClassDetail`
    + `ClassTimeIndex`
      + `ClassTimeIndexItem`
        + `BookingsContainer`
          + `BookingToggle`

+ `/classes/:id/edit`
  + `ClassShow`
  + `ClassForm`
    + `ClassTimeForm`
      + `ClassTimeIndex`
        + `ClassTimeIndexItem`

+ `/new-class`
  + `ClassForm`
            
+ `/profile`
  + `ProfileContainer` 
    + `ClassIndex`
        + `ClassIndexItem`
    + `BookingIndex`
        + `ClassIndexItem`
    + `SaveIndex`
        + `ClassIndexItem` 