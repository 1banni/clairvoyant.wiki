```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "ajax",
        email: "alex534@gmail.com",
        name: "Alex"
      },
      2: {
        id: 2,
        username: "caro",
        email: "caro343@gmail.com",
        name: "Caroline"
      },
      3: {
        id: 3,
        username: "aiguy",
        email: "sm11@aol.com",
        name: "Steve"
      }
    },
    articles: {
      1: {
        id: 1,
        body: "lorem ipsum 1 ...",
        authorId: 1,
        authorName: "Alex",
        authorUsername: "ajax", 
        form: 'blurb',
        category1: 'science',
        category2: 'technology',
        category3: 'news',
        created_at: '2019-12-08'
      },
      2: {
        id: 2,
        body: "lorem ipsum 2 ...",
        authorId: 2,
        authorName: "caroline",
        authorUsername: "caro", 
        form: 'long-form',
        category1: 'world',
        category2: 'economics',
        category3: 'news',
        created_at: '2022-02-13'
      },
      3: {
        id: 3,
        body: "lorem ipsum 3 ...",
        authorId: 1,
        authorName: "Alex",
        authorUsername: "ajax", 
        form: 'image',
        category1: 'art',
        category2: 'renaissance',
        created_at: '2021-11-30'

      }
    },
    comments: {
      1: {
        id: 1,
        body: "wow, great read!",
        authorId: 3,
        authorName: "steve",
        authorUsername: "aiguy", 
        articleId: 2,
        created_at: "2022-06-24"
      }
    },
    likes: {
      1: {
        id: 1,
        like: true,
        dislike: false,
        userId: 1,
        articleId: 1
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    formBodyError: ["Article body cannot be blank"],
  },
  session: { curUserID = 2 }
}
```