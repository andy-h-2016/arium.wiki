```javascript
{   
  users: {
      113: {
          id: 113,
          username: "HanShotFirst497",
          goal: 8,  //(min 1 max 10, we will ask users on signup for their typical consumption and set max to that amount +1cup)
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
        streak: 5, (streak gives double speed)
        userId: 113,
        terrariumId: 123,
      },
      2: {
        id: 2,
        total: 38,
        today: 3,
        streak: 2,    
        userId: 253,
        terrariumId: 199,
      },     
  },

  terrariums: {
      123: {
        id: 1,
        title: "Han's Terrarium!",
        level: 3, //(0-30, increments on reaching goal, decrements if below half of goal, else stays the same, streak gives double speed)
        health: 3, //(min 0, max is user.goal)
        userId: 113,
      },
      199: {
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
     darkMode: true/false, //(dark mode with nightscape and lights) BONUS bonus
  },
  errors: {  
         login: ["Incorrect username/password combination"],
         registration: ["Invalid email/ Email has already been taken"],          
  },
  session: { 
         currentUserId: 253, 
  }
}
```