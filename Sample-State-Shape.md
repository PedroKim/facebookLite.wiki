# Sample State Shape

    {
      entities: {
        posts: {
          1: {
            id: 1,
            body: "Anyone wanna grab a beer?",
            updatedAt: "2019-11-20 12:20:29 -0800",
            authorId: 1,
            friendId: null,
            hidden: true or false
          },
          2: {
            id: 2,
            body: "How are you doing John?",
            updatedAt: "2019-11-04 12:20:29 -0800",
            authorId: 3,
            friendId: 1,
            hidden: true or false
          }
        },
        comments: {
          1: {
            id: 1,
            body: "Me! me! me!",
            postId: 1,
            authorId: 4,
            updatedAt: "2019-11-04 12:20:29 -0800"
          },
          2: {
            id: 2,
            body: "Just chillin, u?",
            postId: 2,
            authorId: 1,
            updatedAt: "2019-11-04 12:20:29 -0800"
          },
          3: {
            id: 3,
            body: "Same same",
            postId: 2,
            authorId: 3,
            updatedAt: "2019-11-04 12:20:29 -0800"
          }
        },
        friends: {
          1: {
            id: 1,
            userId: 3
          }
        },
        pendingFriends: {
          3: {
            id: 3,
            userId: 7,
            request_status: false
          }
        }
      },
      users: {
        1: {
          id: 1,
          email: "john_doe@gmail.com",
          name: "John Doe",
          phoneNumber: "123-456-7890",
          address: "New York, New York",
          birthDate: "1995-03-03",
          gender: "Male",
          bio: "This is John's page",
          profileImgUrl: null,
          coverImgUrl: null,
          authoredPosts: [1],
          authoredComments: [2]
        },
        3: {
          id: 3,
          email: "ken_ryu@gmail.com",
          name: "Ken Ryu",
          phoneNumber: null,
          address: "Flushing, New York",
          birthDate: "1993-08-21",
          gender: "Male",
          bio: "Ken ken ken",
          profileImgUrl: null,
          coverImgUrl: null
          authoredPosts: [2],
          authoredComments: [3]
        },
        4: {
          id: 4,
          email: "tim_smith@gmail.com",
          name: "Tim Smith",
          phoneNumber: null,
          address: "Fort Lee, New Jersey",
          birthDate: "1997-05-07",
          gender: "Male",
          bio: "YOLO",
          profileImgUrl: null,
          coverImgUrl: null,
          authoredPosts: [],
          authoredComments: [1]
        },
        7: {
          id: 7,
          email: "ashley_cole@gmail.com",
          name: "Ashley Cole",
          phoneNumber: null,
          address: null,
          birthDate: "1993-06-22",
          gender: "Female",
          bio: "This is Ashley",
          profileImgUrl: null,
          coverImgUrl: null,
          authoredPosts: [],
          authoredComments: []
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Invalid email/password"],
        post: ["Missing body"]
      },
      session: { currentUserId: 1 }
    }