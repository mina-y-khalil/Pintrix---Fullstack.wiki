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
         title: "Unicorns",
         description: "Pretty ponies with horns",
         pins: [1, 2, 3, 4]
      },
      2: {
         id: 2,
         title: "Colors",
         description: "All the best colors!",
         pins: [5, 6, 7, 8]
      },
   },
   pins: {
      1: {
         id: 1,
         title: "Flamingo",
         description: "Cutest flamingo in town",
         saved: false,
         board_id: null
      },
      2: {
         id: 2,
         title: "Brown Kitty",
         description: "Big scary kitty",
         saved: true,
         board_id: 1
      },
      3: {
         id: 3,
         title: "Gorilla",
         description: "Nice gorilla",
         saved: true,
         board_id: 1
      },
      4: {
         id: 4,
         title: "Banana",
         description: "It's yellow",
         saved: false,
         board_id: null
      },
   },
   comments: {
      1: {
         id: 1,
         title: "Flamingo",
         description: "Cutest flamingo in town",
         saved: false,
         board_id: null
      },
   },
   favorites: {
      1: {
         id: 1,
         title: "Flamingo",
         description: "Cutest flamingo in town",
         saved: false,
         board_id: null
      },
},
   session: {
      user: {
         id: 1,
         name: 'Demo'
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
</pre>