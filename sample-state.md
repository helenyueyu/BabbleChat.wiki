```javascript... 
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'handle1',
        fname: 'Tina',
        lname: 'Fey',
        email: 'headwriter@30rock.nbc',
        to_share: 'English',
        to_learn: 'Spanish', 
        babble_buddies: [2]
      }
      2: {
        id: 2,
        username: 'handle2', 
        fname: 'Amy',
        lname: 'Poehler',
        email: 'parks@pawnee.gov',
        to_share: 'Spanish',
        to_learn: 'English',
        babble_buddies: [1] 
      }
    },
    babbleBooks:  {
      1: {
        id: 1,
        title: 'Spanish',
        terms: { "escuela": "school", "hola": "hello" },
        userId: 1, 
        date: 2019-08-02 18:00:00 PT 
      } 
    }  
  },
  session: { currentUserId: 1 },
  errors: { } 
} 