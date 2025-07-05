The Redux state in this Pinterest clone is organized to efficiently manage user data, boards, pins, and UI interactions. The state is normalized to improve scalability, reduce redundancy, and simplify data retrieval and updates.

<pre>  
{
   users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io"
      },
   },
   boards: {
      1: {
         id: 1,
         user_id: 3
         title: "Unicorns",
         description: "Pretty ponies with horns",
         pins: [1, 2, 3, 4]
      },
      2: {
         id: 2,
         user_id: 2
         title: "Colors",
         description: "All the best colors!",
         pins: [5, 6, 7, 8]
      },
   },
   pins: {
      1: {
         id: 1,
         user_id: 3,
         image_url: "url"
         title: "Flamingo",
         description: "Cutest flamingo in town",
      },
      2: {
         id: 2,
         user_id: 1,
         image_url: "url"
         title: "Brown Kitty",
         description: "Big scary kitty",
      },
      3: {
         id: 3,
         user_id: 2,
         image_url: "url"
         title: "Gorilla",
         description: "Nice gorilla",
      },
      4: {
         id: 4,
         user_id: 1,
         image_url: "url"
         title: "Banana",
         description: "It's yellow",
      },
   },
   comments: {
      1: {
         id: 1,
         user_id: 3,
         pin_id: 2,
         text: "Cutest flamingo in town",
         created_at: "2025-07-05T14:00:00Z"

      },
   },
   favorites: {
       byId: {
         1: { id: 1, user_id: 1, pin_id: 2, created_at: "2025-07-05T14:10:00Z" }
       },
       allIds: [1]
      },
},
   session: {
      user: {
         id: 1,
         username: 'Demo'
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
</pre>