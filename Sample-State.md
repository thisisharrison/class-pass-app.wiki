```js
{
    entities: {
        classes: {
            all: [
                {
                    _id: 1, 
                    ...
                }
            ], 
            new: undefined
        },
        reviews: {
            all: [
                {
                    _id: 1,
                    user: ,
                    text: 'Tough class!'
                }, 
            ],
            new: undefined
        },
        bookings: [
            {
                _id: 10,
                class: 'F45',
            }
        ],
        saves: [
            {
                _id: 20,
                class: '30 min stretching',
            }
        ],
        users: [
            {
                _id: 1, 
                name: 'The Rock'
            }, ...
        ],
        tags: [
            {
                _id: 1,
                name: 'yoga'
            }, ...
        ], 
        languages: [
            {
                _id: 1,
                name: 'english'
            }, ...
        ]
    },
    session: { 
        isAuthenticated: true/false,
        isSignedIn: true/false,
        currentUser: {user},
        localTimeZone: '',
    },
    errors: {
        session: ["Incorrect password"],
        classForm: ["Missing end time"],
        booking: ["Class exceeded limit"],
    },
    ui: {
        loading: true/false, 
        filters: {
            date: '1/1/2021',
            tags: ['yoga', 'crossfit'], 
            languages: ['mandarin', 'english'], 
            timeOfDay: 'After 5pm'
        }
    }
}
```