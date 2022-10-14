## 1. POSTS
### CREATE
- As a logged in user, I would like to make a post so that I can share my day with other people.

#### Acceptance Criteria: I should be able to...
- Click a button on the home/feed page that takes me to a 'create new post' form
- Click a button on my user page that takes me to a 'create new post' form
- Choose the picture/video that I want to post
- Know whenever the picture/video is done loading (uploading to S3)
- Enter in a caption for the post
- Receive error messages if I type too many characters for my caption
- Click a button to cancel the upload if needed and get redirected back to the page I came from
- Click a button that uploads my post when I'm done
- See my new post on my feed after getting redirected to the feed
- See the new post on my profile page
### READ
- As a logged in user, I want to be able to see every user's posts.

#### Acceptance Criteria: I should be able to...
- Go to my home page/feed and see the posts from the people that I follow in chronological order
- Go to someone's profile page and see all of their posts in chronological order
- Go to my profile page and see all of my posts in chronological order
- See the post image/video, author, and caption of all of the posts
- Click on a post to see more details such as the post caption and comments
### UPDATE
- As a logged in user, I want to update a post of mine so that I can correct any mistakes I've made.

#### Acceptance Criteria: I should be able to...
- Click a button on the post's page to take me to a form that has the existing caption there for me to edit
- Change my post's caption
- Receive error messages if I type too many characters
- Click a button to cancel the edit if needed and take me back to the post page
- Click a button that posts the update when I'm ready
- See my updated post on the post page once the edit goes through
### DELETE
- As a logged in user, I want to be able to delete a post of mine.

#### Acceptance Criteria: I should be able to...
- Click a button on the post page that will pop up a confirmation message before completely deleting the post
- Cancel or confirm deletion
- See my post disappear off the page so that I know it's been deleted
- Never see the post on the site again

## 2. Comments

### Create
- As the user when scrolling through the feed you will be able to comment on individual posts 
- Additionally you will be able to comment when a single post is selected
#### Acceptance Criteria: I should be able to...
- Select a text area under a post
- Type desired comment into selected field 
- Should not be able to create the comment if nothing was changed/type, will not be able to click submit "greyed out"
- Click a button to the right of the comment section 
- Choose the picture/video that I want to comment on
- Receive error messages if I type too many characters for my comment
- Click a button that uploads my comment when I'm done
- See my new comment after submitting on the given image

### READ
- You have to be logged in to see any comments on any posts
#### Acceptance Criteria: I should be able to...
- Go to my home page/feed and see the posts with all comments associated with them
- Go to someone's post and see all comments in chronological order
- See the comment with the username of the user that submitted the comment

### UPDATE
- As a logged in user, I want to update a post of mine so that I can correct any mistakes I've made.
#### Acceptance Criteria: I should be able to...
- Should only see a ability to update a comment that belongs to the logged in user
- Should not be able to update the comment if nothing was changed/type, will not be able to click submit "greyed out"
- Receive error messages if I type too many characters
- Click a button to cancel the edit if needed and take me back to the post page/home feed
- Click a button that posts the update when I'm ready
- See my updated post on the post page once the edit goes through

### DELETE
- As a logged in user, I want to be able to delete a post of mine.
- As well the owner of the post can delete any comment on their post
#### Acceptance Criteria: I should be able to...
- Click a button on the post associated to the comment to delete the comment 
- Will only render a delete button if you are the owner of the comment or post

## 3. Likes
### Create
- As the user when scrolling through the feed you will be able to click a like button to like a post.
- Heart icon fills with color  

### Read
- The user will click a number next to the like button to see every other user who liked the post.
- A post will display the number of likes it has received underneath the image.

### Delete
- The user can click the like button again to dislike the post.
- Heart removes fill on heart icon

## 4. Followers

### Create
- Through the explore page, comments, or likes on other's posts, visit a new user's profile and click the follow button.
- After hitting follow button, button transforms into following icon.

### Read
- On any profile, click on the followers or following to display all associated users.

### Delete
- The user can click the following button.
- Clicking the button will render a modal to confirm your decision (unfollow, cancel).
- Selecting unfollow will revert the original following button back to the unfollow state.
- Cancel will close the modal


