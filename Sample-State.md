```javascript
{   
  users: {
      113: {
          id: 113,
          username: "HanShotFirst497",
          donator: false,   
          goal: 5, 
         bio: 'this is my bio'
      },
      253: {
          id: 253,
          username: "FluffIsBest",
          donator: true,
          goal: 8,  //(min 1 max 10; ask users on signup for typical amount and set max to that +1),
         bio: 'this is my bio'
      }
  }, 
 waterTrackers: {  
      1: {
        id: 1,
        total: 38,
        today: 3,
        streak: 5, (streak gives double speed),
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
        level: 3, //(0-30, ++ on daily goal, -- if below half goal, else no change, streak doubles rate)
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