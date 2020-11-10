```javascript
{
    entities: {
      users: {
        1: {
          id: 1,
          username: "ttran193",
          videoIds: [1, 2, 3] 
        },
        2: {
          id: 2,
          username: "jonlol",
          videoIds: [] 
        },
        3: {
          id: 3,
          username: "peoplesband",
          videoIds: [4] 
        }
      },
      videos: {
        1: {
          id: 1,
          title: "CSS Crash Course",
          description: "One hour crash course for everything CSS",
          uploaderId: 1,
          commentIds: [3, 8],
          likeCount: 2986,
          dislikeCount: 32,
          date: 2020-07-23
        },
        3: {
          id: 3,
          title: "HTML Crash Course",
          description: "One hour crash course for everything HTML",
          uploaderId: 1,
          commentIds: [1, 5, 23],
          likeCount: 872,
          dislikeCount: 12,
          date: 2020-10-02 
        },
        4: {
          id: 4,
          title: "People's Nation",
          description: "Chill reggae music",
          uploaderId: 3,
          commentIds: [11, 22, 24],
          likeCount: 29386,
          dislikeCount: 172,
          date: 2020-11-16
        }
      },
      comments: {
        1: {
          id: 1,
          body: "This is the most helpful video about HTML I've found on WeTube",
          authorId: 2,
          videoId: 3,
          date: 2020-07-24
        },
        11: {
          id: 11,
          body: "I love listening to this song when I'm studying",
          authorId: 1,
          videoId: 4,
          date: 2020-11-23
        }
      }
    },
    ui: {
      loading: true/false,
      modal: false
    },
    errors: {
      login: ["There was an error with your E-Mail/Password combination. Please try again."],
      video: ["Title cannot be blank", "Description cannot be blank"],
      comment: ["Body cannot be blank"]
    },
    session: { currentUserId: 32 }
}
```