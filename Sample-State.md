```js
{
    session: { 
        isAuthenticated: true/false,
        isSignedIn: true/false,
        currentUser: {
            _id: 0,
            name: 'Young Grasshopper',
            // We want our state to use object for saves and bookings
            // We can delete from state quickly
            saves: {
                classId: {...}
            },
            bookings: {
                scheduleId: {...}
            }
        },
        localTimeZone: '',
    },
    errors: {
        session: ["Incorrect password"],
        classScheduleForm: ["Missing end time"],
        booking: ["Class exceeded limit"],
    },
    ui: {
        loading: true/false, 
        filters: {
            date: '1/1/2021',
            tags: ['yoga', 'crossfit'], 
            languages: ['spanish', 'english'], 
            timeOfDay: 'After 5pm'
        }
    }, 
    entities: {
        users: [
            {
                _id: 1,
                name: 'Sensai'
            },
            {
                _id: 2,
                name: 'Yoda'
            }
        ],
        classes: {
            all: [
                {
                    _id: 10,
                    name: 'Kung Fu Fighting'
                }
            ],
            new: undefined
        }, 
        schedules: {
            all: [
                {
                    _id: 20,
                    classId: 10,
                    startTime: ...,
                    endTime: ...
                }
            ],
            new: undefined
        }
    }
```