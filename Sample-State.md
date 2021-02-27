```{
  entities: {
    MenuItems: {
      1: {
        id: 1,
	price: $0.00
        name:"Mona Burgers"
	description: “lorem ipsum…”
        ingredients:["lettuce","tomato","etc"],

        
      },
      2: {
        id: 2,
	price: $0.00
        name:"Mona Burgers"
	description: “lorem ipsum…”
        ingredients:["lettuce","tomato","etc"]
        
      },
      3: {
        id: 3,
	price: $0.00
        name:"Mona Burgers"
	description: “lorem ipsum…”
        ingredients:["lettuce","tomato","etc"]
      }
    },
orderItems:{
	1:{ 
		menuItemId: 1
                userId: 1
		quantity: 2
		menuItemName: “Mona Burger”
		menuItemPrice: $0.00,
                Removed:["dairy","lettuce"]
                Notes: "",
                
	}
}
,
    users: {
      11: {
        id: 11,
        username: “name”
	email:”test@user.com”,  
        phoneNumber: 61955555555,
        
        
      },
     address:{
      userId: 1,
      street:"123 hill rd",
      zip: 90210,
      state: "CA",
      city:"Los Angeles"
}
    },
    errors: {
    login: ["Incorrect username/password combination"],
    orderForm: [“Order can not be Processed”],
  },
  session: { currentUserId: 25 }``
}
```