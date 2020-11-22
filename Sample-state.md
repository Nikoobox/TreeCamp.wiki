```
{
    entities: {
    users: {
        1: {
            id: 1,
            firstName: "Nikolay",
            lastName: "Shatalov",
            email: "myemail@gmail.com",
            bookingIds: [1,3,4],
            createdAt: "...",
        },
        4: {
            id: 4,
            firstName: "Karena",
            lastName: "Huang",
            email: "kh@gmail.com",
            bookingIds: [1,2],
            createdAt: "...",
        }
    },
    spots: {
        1: {
            id: 1,
            hostId: 4,
            title: "La Cabane Perchée Treehouse",
            description: "Reminiscent of something out of Disney's Swiss Family Robinson, 
            this quaint little Airbnb treehouse is perfect for anyone looking for a quiet, 
            unique place to stay while visiting France.",
            price: 150,
            country: "France"
            location: "Paris",
            rating: 99,
            latitude: 12.456831,
            longitude: 12.456831,
            createdAt: "...",
            area: {
                id: 1,
                spotId: 1,
                numSites: 1,
                maxGuests: 4,
                parking: true,
                adaAccess: true,
                createdAt: "...",
                updatedAt: "..."
            },
            essential: {
                id: 1,
                spotId: 1,
                elevator: false,
                campfire: true,
                parking: true,
                toilet: true,
                pets: true,
                createdAt: "...",
                updatedAt: "..."
            },
            amenity: {
                id: 1,
                spotId: 1,
                portable_water: true,
                kitchen: true,
                shower: true,
                wifi: true,
                electricity: true,
                bugsSpray: true,
                zipLine: true,
                createdAt: "...",
                updatedAt: "..."
            },
            detail: {
                id: 1,
                spotId: 1,
                minNights: 3,
                checkIn: 'after 12pm',
                checkOut: 'after 10am',
                cancelationPolicy: 'strict',
                onArrival: 'meet and greet',
                responseTime: '20 minutes',
                createdAt: "...",
                updatedAt: "..."
            },
            activity: {
                id: 1,
                spotId: 1,
                minNights: 3,
                biking: true,
                fishing: false,
                stargazing: true,
                zipLining: true,
                hiking: false,
                wildlifeWatching: false,
                createdAt: "...",
                updatedAt: "..."
            },
            reviewIds: [1,2,3...],
            imageUrl: ['url1','url2']
    },
     bookings: {
        1: {
            id: 1,
            visitorId: 4,
            spotId: 1,
            numVisitors: 4,
            checkinDate: '2020-09-22',
            checkoutDate: '2020-09-25',
            totalCost: 450,
            createdAt: "...",
            updatedAt: "..."

        },
    reviews: {
        1: {
            id: 1,
            title: "Great place!",
            body: "The most romantic place I have ever been",
            authorId: 4,
            spotId: 1,
            createdAt: "...",
            updatedAt: "..."

        },
         3: {
            id: 3,
            title: "Unique experience",
            body: "Strongly recommend",
            authorId: 1,
            spotId: 2,
            createdAt: "...",
            updatedAt: "..."

        }
    },
    ui: {
        loading: true/false
        modal: true/false
    },
    session{
        session: {currentUserId: 2}
    },
    errors: {
        login:["incorrect username/password combination"]
    }
}
```