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
>* posts: { postId: { image: url, caption: string, likes: int }, postId: { image: url, caption: string, likes: int }, postId: { image: url, caption: string, likes: int } }
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: { commentId: { userId: int , username: string, body: string }, commentId: { userId: int,  username: string, body : string }, commentId: { userId: int, username: string, body: string } }
* }

# Clicking on a username for profile

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: { postId: { image: url, caption: string, likes: int }, postId: { image: url, caption: string, likes: int }, postId: { image: url, caption: string, likes: int } }
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: { commentId: { userId: int , username: string, body: string }, commentId: { userId: int,  username: string, body : string }, commentId: { userId: int, username: string, body: string } }
* }
>* currentProfile: { user: {userId: int, username: string, profilePicture: string}}