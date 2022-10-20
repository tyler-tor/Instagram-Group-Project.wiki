Welcome to the Instagram-Group-Project wiki!


## API Documentation

## All endpoints that require authentication

All endpoints require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

## Get the Current User (Going to Profile Page)

Returns the information about the current user that is logged in.
Returns all the posts owned (created) by the current user.

- Require Authentication: true
- Request

  - Method: Get
  - URL: /me
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "username": "jsmith",
      "email": "john.smith@gmail.com",
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "likes": 0,
          "commentCount": 2,
          "imageUrl": "thisphoto.com"
        }
      ]
    }
    ```

## Get all posts by all users

Returns all the posts by all users. Ability to follow any user and like any post here

- Require Authentication: true
- Request

  - Method: Get
  - URL: /
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "username": "jsmith",
      "email": "john.smith@gmail.com",
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "likes": 0,
          "commentCount": 2,
          "imageUrl": "thisphoto.com"
        }
      ]
    }
    ```

## Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: Post
  - URL: /users/login
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "credential (email/username)": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "username": "jsmith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "Credential": "Credential is required",
        "password": "Password is required"
      }
    }
    ```

## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: Post
  - URL: /users/signup
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "username": "jsmith",
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "username": "jsmith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Invalid credential",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## Get all Posts from Following

Returns all the posts.


- Require Authentication: True
- Redirect to login page if authentication is false
- Request

  - Method: Get
  - URL: /me/posts/following
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "imageUrl": "thisphoto.com",
          "caption": "Post by user 1",
          "likes": 0
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "Comments": [
             {
              "userId": 1,
              "username": "jsmith",
              "body": "this comment for image 1"
            }
          ]
        }
      ]
    }
    ```

## Create a Post

Creates and returns a new spot.

- Require Authentication: true
- Request

  - Method: Post
  - URL: /posts
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
        {
          "imageUrl": "thisphoto.com",
          "caption": "Post by user 1"
        }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "imageUrl": "thisphoto.com",
          "caption": "Post by user 1",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "imageUrl": "Image Url is required",
        "caption": "Caption is required"
      }
    }
    ```

## Edit a Post

Updates and returns an existing post.

- Require Authentication: true
- Require proper authorization: Post must belong to the current user
- Request

  - Method: Put
  - URL: /posts/:postId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "caption": "Image 2 caption"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "imageUrl": "thisimage.com",
      "caption": "image 2 caption"
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "caption": "Caption is required"
      }
    }
    ```

- Error response: Couldn't find a Post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## Delete a Post

Deletes an existing post.

- Require Authentication: true
- Require proper authorization: Post must belong to the current user
- Request

  - Method: Delete
  - URL: /posts/:postId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```


## Get all Comments by a Post's id

Returns all the reviews that belong to a spot specified by id.

- Require Authentication: false
- Request

  - Method: Get
  - URL: /posts/:postId/comments
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Comments": [
        {
          "id" : 1
          "body" : "This is a comment"
          "User": {
            "id": 1,
            "username": "jSmith",
          }
        }
      ]
    }
    ```

- Error response: Couldn't find a Post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## Create a Comment for a Post based on the Post's id

Create and return a new comment for a spot specified by id.

- Require Authentication: true
- Request

  - Method: Post
  - URL: /posts/:postId/comments
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "body": "This was an awesome post!",
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "postId": 1,
      "body": "This was an awesome spot!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "body": "Comment text is required",
      }
    }
    ```

- Error response: Couldn't find a Post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }

    ```


## Edit a Comment

Update and return an existing comment.

- Require Authentication: true
- Require proper authorization: Comment must belong to the current user
- Request

  - Method: Put
  - URL: posts/:postId/comments/:commentId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "comment": "This is still an awesome spot!",
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "postId": 1,
      "body": "This is still an awesome spot!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "body": "Review text is required",
      }
    }
    ```

- Error response: Couldn't find a comment with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

## Delete a Comment

Delete an existing review.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user
- Request

  - Method: Delete
  - URL: /posts/:postId/comments/:commentId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a comment with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

- Error response: Couldn't find a post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## Likes

## Get all users that liked post
- Require Authentication: true

- Request

  - Method: GET
  - URL: /posts/:postId/likes
  - Headers:
    - Content-Type: application/json

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
       "Users" : [
                   {
                     "id": 1
                     "username": "jsmith"
                     "profilePic": "imageurl"
                   }
               ]
    }
    ```
- Error response: Couldn't find a post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## Like a post
- Require Authentication: true

- Request

  - Method: Post
  - URL: /posts/:postId/likes
  - Headers:
    - Content-Type: application/json
  - Body:    
    ```json
    {
      "userId": 1
      "postId": 2
    }
    ```
- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
       "userId": 1
       "postId": 2
    }
    ```
- Error response: Couldn't find a post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```
## Unlike a post
- Require Authentication: true

- Request

  - Method: DELETE
  - URL: /posts/:postId/likes
  - Headers:
    - Content-Type: application/json
  - Body:    
    ```json
    {
      "userId": 1
      "postId": 2
    }
    ```
- Error response: Couldn't find a post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## Follows

## Get users followers
- Require Authentication: true

- Request

  - Method: GET
  - URL: /users/:userId/followers
  - Headers:
    - Content-Type: application/json


- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
       "Users":[
                {
                   "id": 2,
                   "username": "jdoe"
                   "profilePic": "imageurl"
                }
             ]
    } 
    ```
- Error response: Couldn't find a post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "user couldn't be found",
      "statusCode": 404
    }
    ```

## Get users that current user is following
- Require Authentication: true

- Request

  - Method: GET
  - URL: /users/:userId/following
  - Headers:
    - Content-Type: application/json

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
       "Users":[
                {
                   "id" : 3,
                   "username" : "jsmith"
                   "profilePic" : "imageurl"
                }
             ]
    } 
    ```
- Error response: Couldn't find a post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "user couldn't be found",
      "statusCode": 404
    }
    ```
## Follow a user
- Request will use url params for followingUserId

  - Method: POST
  - URL: /users/:userId/following
  - Headers:
    - Content-Type: application/json

  - Body:

    ```json
    {
       "currentUserId" : 1
       "followingUserId" : 2
    } 
    ```
- Successful Response

  - Status Code: 201
  - Body:

    ```json
    {
      "message" : "followed user :userId"
    } 
    ```
- Error response: Couldn't find a post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "user couldn't be found",
      "statusCode": 404
    }
    ```
## Unfollow a user
- Request will use url params for followingUserId

  - Method: DELETE
  - URL: /users/:userId/following
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
       "currentUserId" : 1
       "followingUserId" : 2
    } 
    ```
  - Successful Response

  - Status Code: 201
  - Body:

    ```json
    {
      "message" : "unfollowed user :userId"
    } 
    ```
- Error response: Couldn't find a post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "user couldn't be found",
      "statusCode": 404
    }
    ```
