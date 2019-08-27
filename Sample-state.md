```js
{
entities: {
  users: {
    1: {
      id: 1,
      username: 'uwgnol1612',
      }
  },
  spots: {
    1: {
      id: 1,
      name: 'Lakeside Cabin'
      location: 'Denver',
      maxCapcity: 4,
      dailyCost: 100,
      availability: true
    },
    2: {
      id: 2,
      name: 'Muir Wood Camping
      location: 'SF',
      maxCapcity: 6,
      dailyCost: 150,
      availability: true
    }
  },
  bookings: {
    1: {
      id: 1,
      userId: 3,
      spotId: 1,
      guestNum: 4,
      checkInDate: 08-09-2019,
      checkOUtDate: 10-09-2019,
      totalCost: 200 
      }
    2: {
      id: 2,
      userId: 2,
      spotId: 2,
      guestNum: 5,
      checkInDate: 18-09-2019,
      checkOUtDate: 20-09-2019,
      totalCost: 300
      }
  },
  reviews: {
    1: {
      id: 1,
      userId: 3,
      spotId: 1,
      body: "Good place for camping!"
      }
    2: {
      id: 2,
      userId: 2,
      spotId: 1,
      body: "Would go again!"
      }
  },
  ui: {
      loading: true/false
  },
  errors: {

      userErrors: [],
      sessionErrors: [],
      bookingErrors: [],
      reviewErrors: [],

  },
  session: {
      currentUserId: 2
  }
}
}

```