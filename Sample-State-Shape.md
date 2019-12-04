# Sample State Shape
    {
      entities: {
        posts: {
          1: {
            id: 1,
            body: "Anyone wanna grab a beer?",
            updated_at: "2019-11-20 12:20:29 -0800"
            author_id: 1,
            friend_id: null,
            hidden: true/false
          },
          2: {
            id: 2,
            body: "How are you doing John?",
            updated_at: "2019-11-04 12:20:29 -0800"
            author_id: 3,
            friend_id: 1,
            hidden: true/false
          }
        },
        comments: {
          1: {
            id: 1,
            body: "Me! me! me!",
            post_id: 1,
            author_id: 4,
            updated_at: "2019-11-04 12:20:29 -0800"
          },
          2: {
            id: 2,
            body: "Just chillin, u?",
            post_id: 2,
            author_id: 1,
            updated_at: "2019-11-04 12:20:29 -0800"
          },
          3: {
            id: 3,
            body: "Same same",
            post_id: 2,
            author_id: 3,
            updated_at: "2019-11-04 12:20:29 -0800"
          }
        },
        profiles: {
          1: {
            id: 1,
            user_id: 1,
            phone_number: "123-456-7890",
            address: "New York, New York",
            birth_date: "1995-03-03",
            bio: "This is John's page",
            profile_img_url: null,
            cover_img_url: null
          },
          3: {
            id: 3,
            user_id: 3,
            phone_number: null,
            address: "Flushing, New York",
            birth_date: "1993-08-21",
            bio: "Ken ken ken",
            profile_img_url: null,
            cover_img_url: null,
          },
          4: {
            id: 4,
            user_id: 4,
            phone_number: null,
            address: "Fort Lee, New Jersey",
            birth_date: "1997-05-07",
            bio: "YOLO",
            profile_img_url: null,
            cover_img_url: null
          }
        },
        friends: {
          1: {
            id: 1,
            user_id: 3
          }
        },
        pendingFriends: {
          3: {
            id: 3,
            user_id: 7,
            request_status: false
          }
        },
        users: {
          1: {
            id: 1,
            email: "john_doe@gmail.com",
            name: "John Doe",
            authored_posts: [1],
            authored_comments: [2]
          },
          3: {
            id: 3,
            email: "ken_ryu@gmail.com",
            name: "Ken Ryu",
            authored_posts: [2],
            authored_comments: [3]
          },
          4: {
            id: 4,
            email: "tim_smith@gmail.com",
            name: "Tim Smith",
            authored_posts: [],
            authored_comments: [1]
          },
          7: {
            id: 7,
            email: "ashley_cole@gmail.com",
            name: "Ashley Cole",
            authored_posts: [],
            authored_comments: [1]
          }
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