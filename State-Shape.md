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
           review_id: [1,2,3,4]
         },
         2: { 
           id: 2
           name: 'lilia',
           category: 'pasta',
           location: 'williamsburg',
           review_star: 5,
           review_count: 100,
           reservations_booked_today: 20
           review_id: [11,21,31,41]
         },
         3: { 
           id: 3
           name: 'naked dog',
           category: 'northern italian',
           location: 'green point',
           review_star: 5,
           review_count: 50,
           reservations_booked_today: 20
           review_id: [1,2,3,4]

         }  
      },
      user: {
        5: {
         id: 5,
         name: 'william'
         res_ids: [122,123,124]
         sav_ids: [125,126,128]
        } 
      } 

      reviews: {
          1:{   
           id: 1,
           user_id: 5,
           restaurant_id: 3,
           body: 'this is a review!,
           stars: 4
         }
          2:{   
           id: 2,
           user_id: 5,
           restaurant_id: 2,
           body: 'this is a review!,
           stars: 4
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


