```JS
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "First Video on TumblyTube!",
        description: "Hey everyone! Please subscribe to my channel for weekly food adventure vlogs 🥘 ",
        author_id: 20,
        likes: 0,
      },
      2: {
        id: 2,
        title: "These are the best keyboard switches?",
        description: "Here I explain why Cherry MX Brown switches don't deserve a penny of your hard earned money",
        likes: 57,
        author_id: 15,
      },
      3: {
        id: 3,
        title: "Top 3 IDEs for software development",
        description: "Watch to find out why Google Docs is #1",
        likes: 30000,
        author_id: 15,
      }
    },      
    users: {
      15: {
        id: 15,
        username: "swimmers_body",
        email: "avatar@sixmonths.com",
        pfpUrl: "https://live.staticflickr.com/2329/32075144824_6d4515952a_b.jpg",
      },
      20: {
        id: 20,
        username: "blaZingsmilex3",
        email: "blazingsmilex3@gmail.com",
        pfpUrl: "https://upload.wikimedia.org/wikipedia/commons/thumb/1/11/Shutki_maach.jpg/800px-Shutki_maach.jpg",
      },
      69: {
        id: 69,
        username: "lakhtose",
        email: "3dmuscle.nyc@gmail.com",
        pfpUrl: "",
      }     
    },
    comments: {
      1: {
        id: 1,
        body: "This is great! How do I install Google Docs on my Windows Vista?",
        video_id: 3,
        author_id: 69,
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false,
  },
  errors: {
    login: ["Incorrect email and/or password! Please try again."],
    videos: ["Title can't be empty"],
    comments: ["comments can't be empty"]
  },
  session: { currentUserId: 15 }
}
```