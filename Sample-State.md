```js
{
  entities: {
    projects: {
      1: {
        id: 1,
        title: "",
        description: ,
        end_date: ,
        funding_goal: ,
        funding_amnt: 
      },
      2: {
        id: 1,
        title: "",
        description: ,
        end_date: ,
        funding_goal: ,
        funding_amnt: 
      },
     
    users: {
      11: {
        id: 11,
        name: "",    
        email: "",
      },
      25: {
        id: 11,
        name: "",    
        email: "",
      }
    },

    rewards: {
      11: {
        id: 11,
        min_amount: ,    
        title: ,
      },
      25: {
        id: 25,
        min_amount: ,    
        title: ,
      }
    },
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect email/password combination"],
    projectForm: ["Please fill in all required fields"],
    rewardForm: ["Please fill in all required fields"]
  },

  session: { currentUserId: 25 }
}