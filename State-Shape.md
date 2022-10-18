# Project Planning State Shape

# Slices of State

## Home Page, non logged in user
* state: {
>* session: {}
>* posts: {}
>* comments: {}
>* users: {}
>* currentProfile: {}
* }

## After Logging In
* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: { postId: { image: url, caption: string, likes: int }, postId: { image: url, caption: string, likes: int }, postId: { image: url, caption: string, likes: int } }
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: { commentId: { userId: int , username: string, body: string }, commentId: { userId: int,  username: string, body : string }, commentId: { userId: int, username: string, body: string } }
* }


# Clicking on a post in a profile

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: { postId: { image: url, caption: string, likes: int }}
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: { commentId: { userId: int , username: string, body: string }, commentId: { userId: int,  username: string, body : string }, commentId: { userId: int, username: string, body: string } }
* }

# Clicking on a username for profile

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: { postId: { image: url, caption: string, likes: int }, postId: { image: url, caption: string, likes: int }, postId: { image: url, caption: string, likes: int } }
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: { commentId: { userId: int , username: string, body: string }, commentId: { userId: int,  username: string, body : string }, commentId: { userId: int, username: string, body: string } }
>* currentProfile: { user: {userId: int, username: string, profilePicture: string}}
* }

# Clicking on likes for post to view all likes

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: { postId: { image: url, caption: string, likes: int }}
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: {}
* }

# Clicking on a comments for post

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: { postId: { image: url, caption: string, likes: int }}
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: { commentId: { userId: int , username: string, body: string }, commentId: { userId: int,  username: string, body : string }, commentId: { userId: int, username: string, body: string } }
* }

# Clicking to view all users followers/following

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: {}
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: {}
* }
