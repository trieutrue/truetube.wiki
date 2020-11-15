```javascript
{
    entities: {
      users: {
        1: {
          id: 1,
          username: "ttran193",
          videoIds: [1, 2, 3],
          subscribeCount: 1325,
          likedVideosIds: [],
          subscriptionIds: []
        },
        2: {
          id: 2,
          username: "jonlol",
          videoIds: [],
          subscribeCount: 0,
          likedVideosIds: [1, 2, 3],
          subscriptionIds: [1, 3]
        },
        3: {
          id: 3,
          username: "peoplesband",
          email: "peoples_band@peoplesband.com"
        }
      },
      videos: {
        1: {
          id: 1,
          title: "CSS Crash Course",
          description: "One hour crash course for everything CSS",
          uploaderId: 1,
          commentIds: [3, 8],
          viewCount: 218994,
          likeCount: 2986,
          dislikeCount: 32,
          date: 2020-07-23
        },
        3: {
          id: 3,
          title: "HTML Crash Course",
          description: "One hour crash course for everything HTML",
          uploaderId: 1,
          commentIds: [1, 5, 11, 23],
          viewCount: 18994,
          likeCount: 872,
          dislikeCount: 12,
          date: 2020-10-02 
        },
        4: {
          id: 4,
          title: "People's Nation",
          description: "Chill reggae music",
          uploaderId: 3,
          commentIds: [22, 24],
          viewCount: 12987512,
          likeCount: 29386,
          dislikeCount: 172,
          date: 2020-11-16
        }
      },
      comments: {
        1: {
          id: 1,
          body: "This is the most helpful video about HTML I've found on WeTube",
          replies: [11],
          upvoteCount: 4,
          authorId: 2,
          videoId: 3,
          parentCommentId: null,
          date: 2020-07-24
        },
        11: {
          id: 11,
          body: "This video is trash!",
          replies: [],
          upvoteCount: -3,
          authorId: 1,
          videoId: 4,
          parentCommentId: 1,
          date: 2020-11-23
        }
      }
    },
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["There was an error with your Username/Password combination. Please try again."],
      upload: ["Title cannot be blank", "Description cannot be blank"] || ["Please fill in the required fields"],
      comment: ["Body cannot be blank"]
    },
    session: { currentUserId: 32 }
}
```