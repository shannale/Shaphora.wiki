```js
{
  entities: {
    ratings: {
      1: {
         id: 1,
         rating: 3/5,
         comment: "Good coverage for everyday use. Fragrant is overpowering.",
         userId: 2,
         productId: 1
      },
      2: {
         id: 2,
         rating: 4/5,
         comment: "Had skin improvements within a week of daily use. Product is a little too expensive.",
         userId: 1,
         productId: 3
      }
    },
    products: {
      1: {
         id: 1,
         name: "All-Nighter Foundation",
         brand:"Urban Decay",
         description: "All Nighter Liquid Foundation comes in a sleek, edgy bottle that has a luxurious, highly metallized gunmetal effect 
         with asymmetric cutouts. As cool as it looks, it’s also practical; the shade is clearly visible, but the bottle never looks messy. 
         It’s also equipped with an airless pump—so it’s easy to get out every last bit of product.",
         price: "40.00",
         image: "image_url",
      }
    },
    cartItems: {
       1: {
         id: 3,
         userId: 4,
         productId: 2,
         quantity: 2,
         price: "24.00"    
       },
       2: {
         id: 4,
         userId: 2,
         productId: 7,
         quantity: 1,
         price: "30.00"      
       }
     },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect credentials"],
    ratingForm: ["Rating cannot be 0"],
  },
  session: { currentUserId: 50 }
}
```