```JS
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "First Video on TumblyTube!",
        description: "Hey everyone! Please subscribe to my channel for weekly food adventure vlogs 🥘 ",
        authorId: 20,
        likes: 0,
        views: 0,
      },
      2: {
        id: 2,
        title: "These are the best keyboard switches?",
        description: "Here I explain why Cherry MX Brown switches don't deserve a penny of your hard earned money",
        likes: 57,
        authorId: 15,
        views: 1021,
      },
      3: {
        id: 3,
        title: "Top 3 IDEs for software development",
        description: "Watch to find out why Google Docs is #1",
        likes: 30000,
        authorId: 15,
        views: 99999,
      }
    },      
    users: {
      15: {
        id: 15,
        username: "swimmers_body",
        email: "avatar@sixmonths.com",
      },
      20: {
        id: 20,
        username: "blaZingsmilex3",
        email: "blazingsmilex3@gmail.com",
      },
      69: {
        id: 69,
        username: "lakhtose",
        email: "3dmuscle.nyc@gmail.com",
      }     
    },
    comments: {
      1: {
        id: 1,
        body: "This is great! How do I install Google Docs on my Windows Vista?",
        videoId: 3,
        authorId: 69,
      }
    },
  },
  ui: {
    modal: true/false,
  },
  errors: {
    login: ["Incorrect email and/or password! Please try again."],
    videos: ["Title can't be empty"],
  },
  session: { currentUserId: 15 }
}
```