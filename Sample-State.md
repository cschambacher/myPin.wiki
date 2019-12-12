```
{
  entities: {
    pins: {
      1: {
        id: 1,
        url: "gardentherapy.ca"
        title: "Limoncello",
        description: "Before you discard the peel of a Meyer lemons, take a look at this recipe for Meyer 
                      limoncello. It's sweet and aromatic. Best of all, it's easy to make.",
        authorId: 11,
      },
      2: {
        id: 2,
        url: "shape.com"
        title: "10 Healthy Drinks for Staying Warm",
        description: "Skip the line at Starbucks and make these healthy hot drinks at home.",
        authorId: 25,
      },
      3: {
        id: 3,
        url: "annies-eats.com"
        title: "Lemon Raspberry Yogurt Pops",
        description: " Since making the strawberry yogurt pops, I’ve been dreaming up all sorts of flavor combos 
                     I would like to try in popsicle form. Some are cocktail popsicles for grown ups only.",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "ria85",
        authoredPinIds: [1, 3],
        authoredBoardsIds: [10],
        followedUsersIds: [25],        
      },
      25: {
        id: 25,
        username: "party_planner",
        authoredPinIds: [2],
        authoredBoardsIds: [11],
        followedUsersIds: [11],   
      }
    },
    boards: {
      10: {
        title: "Boozy_woozy",
        authorId: 11,
        visibility: true,
        BoardPinsIds: [1, 3]
      },
      11: {
        title: "Party",
        authorId: 25,
        visibility: false,
        BoardPinsIds: [1, 2]
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    PinForm: ["url cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```