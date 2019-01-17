# State Shape

{
      
      entities: {
      restaurants: {
         1: { 
           id: 1
           name: 'Emmy Squared',
           category: 'pizza',
           location: 'east village',
           review_star: 5,
           review_count: 100,
           reservations_booked_today: 12
         },
         2: { 
           id: 2
           name: 'lilia',
           category: 'pasta',
           location: 'williamsburg',
           review_star: 5,
           review_count: 100,
           reservations_booked_today: 20
         },
         3: { 
           id: 3
           name: 'naked dog',
           category: 'northern italian',
           location: 'green point',
           review_star: 5,
           review_count: 50,
           reservations_booked_today: 20
         }  
      },
      user: {
        5: {
         id: 5,
         name: 'william'
        } 
      }  

     },

     ui: {

      loading: true/false

      },

     errors: {
      
       login: ["Incorrect username/password combination"],
       booking: ["Time does not exist", "Party size not available"]
     
      },

     
     session: {currentUserId: 5}

}


