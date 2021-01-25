```js
{
    entities: {
        classes: {
            all: {
                _id: 1, 
                ...
            }, 
            new: undefined
        },
        bookings: {
            all: {
                _id: 10,
                class: 'F45'
            },
            new: undefined
        },
        saves: {
            all: {
                _id: 20,
                class: '30 min stretching'
                ...,
            },
            new: undefined
        },
        tags: {
            all: {
                _id: 1,
                name: 'Yoga'
            }
        }
    },
    session: { 
        isAuthenticated: true/false,
        isSignedIn: true/false,
        currentUserId: 25,
        localTimeZone: ,
    },
    errors: {
        session: ["Incorrect password"],
        classForm: ["Missing end time"],
        booking: ["Class exceeded limit"],
    },
    ui: {
        loading: true/false
    }
}
```