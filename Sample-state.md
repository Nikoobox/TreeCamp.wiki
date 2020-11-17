```
{
    entities: {
    users: {
        1: {
            id: 1,
            firstname: "Nikolay",
            lastname: "Shatalov",
            email: "myemail@gmail.com",
            all_bookings: [1,2,3,4],
            created_at: "...",
        },
        4: {
            id: 4,
            firstname: "Karena",
            lastname: "Huang",
            email: "kh@gmail.com",
            all_bookings: [1,2,3,4],
            created_at: "...",
        }
    },
    spots: {
        1: {
            id: 1,
            host_id: 4,
            title: "La Cabane Perchée Treehouse",
            description: "Reminiscent of something out of Disney's Swiss Family Robinson, 
            this quaint little Airbnb treehouse is perfect for anyone looking for a quiet, 
            unique place to stay while visiting France. This little hut overlooks a beautiful 
            view of the countryside",
            price: 150,
            country: "France"
            location: "Paris",
            rating: 99,
            latitude: 12.456831,
            longitude: 12.456831,
            created_at: "...",
            area: {
                id: 1,
                spot_id: 1,
                num_sites: 1,
                max_guests: 4,
                parking: true,
                ada_access: true,
                created_at: "...",
                updated_at: "..."
            },
            essential: {
                id: 1,
                spot_id: 1,
                elevator: false,
                campfire: true,
                parking: true,
                toilet: true,
                pets: true,
                created_at: "...",
                updated_at: "..."
            },
            amenity: {
                id: 1,
                spot_id: 1,
                portable_water: true,
                kitchen: true,
                shower: true,
                wifi: true,
                electricity: true,
                bugs_spray: true,
                zip_line: true,
                created_at: "...",
                updated_at: "..."
            },
            detail: {
                id: 1,
                spot_id: 1,
                min_nights: 3,
                check_in: 'after 12pm',
                check_out: 'after 10am',
                cancelation_policy: 'strict',
                on_arrival: 'meet and greet',
                response_time: '20 minutes',
                created_at: "...",
                updated_at: "..."
            },
            activity: {
                id: 1,
                spot_id: 1,
                min_nights: 3,
                biking: true,
                fishing: false,
                stargazing: true,
                zip_lining: true,
                hiking: false,
                wildlife_watching: false,
                created_at: "...",
                updated_at: "..."
            }
       
    },
     bookings: {
        1: {
            id: 1,
            visitor_id: 4,
            spot_id: 1,
            num_visitors: 4,
            checkin_date: '2020-09-22',
            checkout_date: '2020-09-25',
            total_cost: 450,
            created_at: "...",
            updated_at: "..."

        },
    reviews: {
        1: {
            id: 1,
            title: "Great place!",
            body: "The most romantic place I have ever been",
            author_id: 4,
            spot_id: 1,
            created_at: "...",
            updated_at: "..."

        },
         3: {
            id: 3,
            title: "Unique experience",
            body: "Strongly recommend",
            author_id: 1,
            spot_id: 2,
            created_at: "...",
            updated_at: "..."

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