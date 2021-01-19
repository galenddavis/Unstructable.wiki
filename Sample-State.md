```js


{
    entities: {
        users: {
            1: {
                id: 1,
                username: "David", 
                occupation: "student",
                email: "test@email.com",
                location: "USA",
                user_bio: "Entry level programmer with a passion for making",
                website: "www.david.edu"

            },
            2: {
                id: 2,
                username: "CallmeGalen", 
                occupation: "Hobbyist",
                email: "glen@email.com,
                user_bio: "",
                website: ""

            }
        }

        projects: {
            1: {
                id: 1,
                title: "Some kind of Solar-powered haircut machine.",
                body: "These are the initial blueprints that I drew up for a...etc",
                creator_id: 1,
                category: "tech",
                keys: ['computers, arduino'],
                favorites: [1, 3, 27],
                views: 90, 
                commments: [1]
            }
            2: {
                id: 2,
                title: "Automated sprinkler system",
                body: "Started to build an automatic sprinkler to keep the squirrels...etc",
                creator_id: 2,
                category: "tech",
                keys: ['computers', 'arduino', 'resistors'],
                favorites: [1, 2, 3],
                views: 7, 
                commments: [1, 9]
            }
        }
        steps: {
            1: {
                id: 1,
                title: "Step 1: Look up the price of solar panels",
                body: "So it turns out that solar panels are super expensive.",
                project_id: 1, 
                media: "https://pics.me.me/thumb_a-blurry-picture-of-a-cat-42398197.png"

            }
            2: {
                id: 2,
                title: "Step 2: Look up how to built my own solar panels.",
                body: "So it turns out that solar panels are super complicated.",
                project_id: 1
            }
        }

        comments: {
            1: {
                id: 1, 
                project_id: 2, 
                author_id: 1,
                body: "Amazing progress man. It's been six year, but I can't wait to see how it turns out.",
                comment_style: "comment"
            }
            2: {
                id: 2, 
                project_id: 1, 
                author_id: 8,
                body: "Dude, I really don't think you can build your own solar panels.",
                comment_style: "tip"
            }
        }

        followers: {
            1: {
                id: 1,
                user_id: 1,
                following_id: 2,
            }
        }

        favorites: {
            1: {
                id: 1,
                project_id: 1,
                user_id: 5
            }
        }

    }

    session: { 
        currentUserId: 1
    }

    ui: {
        loading: true/false, 
    }

    errors: {
        login: ["Username or password incorrect", "Username cannot be blank"],
        createProject: ["Project body cannot be blank", "Project title cannot be blank", "Project needs a category"],
        createComment: ["Must be logged in to comment"]
    }

}
```