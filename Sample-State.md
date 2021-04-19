```javascript
{   
  users: {
      113: {
          id: 113,
          username: "HanShotFirst497",
          goal: 8,  //(min 1 max 10)
          donator: false,    
      },
      253: {
          id: 253,
          username: "FluffIsBest",
          goal: 5,
          donator: true,
      }
  }, 
 water: {
      1: {
        id: 1,
        total: 38,
        today: 3,
        userId: 113,
        terrariumId: 123,
      },
      2: {
        id: 2,
        total: 38,
        today: 3,    
        userId: 253,
        terrariumId: 199,
      },     
  },
  terrariums{
      199: {
        id: 1,
        title: "Han's Terrarium!",
        level: 3, //(changes to new background at 7 and 14 and 21)
        health: 3, //(min 0, max is user.goal)
        userId: 113,
      },
      123: {
        id: 2,
        title: "Fluff's Terrarium!",
        level: 1, 
        health: 6,
        userId: 253,        
      },
    },    
  ui: {
    loading: true/false,
    modal: true/false,
    darkMode: true/false
  },
  errors: {
      sessionErrors: {
                   login: ["Incorrect username/password combination"]                   
      },
  },
  session: { currentUserId: 253 }
}
```