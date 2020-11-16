```
{
    entities: {
    users: {
        1: {
            id: 1,
            firstname: "Nikolay",
            lastname: "Shatalov",
            email: "myemail@gmail.com",
            created_at: "...",
        },
        4: {
            id: 4,
            firstname: "Karena",
            lastname: "Huang",
            email: "kh@gmail.com",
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
            latitude: 12.456831,
            longitude: 12.456831,
            created_at: "...",
        },
        2: {
            id: 2,
            title: "Treehouse Blue Mountains",
            body: "This secluded treehouse is perched above 600 acres of private wilderness in 
            Australia's Blue Mountains. Meant for adults, the treehouse features a queen-sized 
            bed, fireplace, and floor-to-ceiling windows with stunning views of Bowen's Creek Gorge.",
            location: "Australia",
        }
    },
    reviews: {
        1: {
            id: 1,
            title: "Great place!",
            body: "The most romantic place I have ever been",
            author_id: 4,
            treehouse_id: 1,
            created_at: "...",
            updated_at: "..."

        },
         3: {
            id: 3,
            title: "Unique experience",
            body: "Strongly recommend",
            author_id: 1,
            treehouse_id: 2,
            created_at: "...",
            updated_at: "..."

        }
    },
    ui: {
        loading: true/false
        modal: true/false
    },
    session{
        id:null
    },
    errors: {
        session: {id: null}
    }
}
```