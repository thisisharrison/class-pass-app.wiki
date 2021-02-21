```js
{
  entities: {
    classTimes: {
      all: [{
        _id,
        class: {
          _id,
          name,
          ...
        },
        startTime,
        endTime,
        students: [
          {
            // still need to populate this
            email,
            fname,
            lname,
            photo
          },
          {...}
        ]
      }, 
      {...}
    ], new: undefined},
    classes: {
      all: {
        _id1: {
          admin: {
            _id,
            fname,
            ...
          },
          classTimes: [{
            _id,
            startTime,
            endTime
          }],
          description: 'abc',
          name: 'name',
          tags: ['sample', 'state'],
          languages: ['English']
        },
        _id2: {...}
      }, 
      new: undefined
    },
    dashboard: {bookings: [{...}], saves: [{...}], classes: [{...}]}
  },
  errors: {
    session: {...}, classes: {...}, classtimes: {...}
  },
  session: {
    isAuthenticated: true, 
    isAdmin: false, 
    user: {...}
  }
  ui: {
    filters: {options: {
      options: {tags: ['Yoga'], startTime: [1614268800]}
    }, queryParams: "?tags=Yoga&startTime=1614268800"},
    greetings: {promptLogin: false, promoBanner: true},
    loading: {indexLoading: false, detailLoading: false}
  }
}
```