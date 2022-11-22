## Welcome to the Photo-Genius MVP Feature List:
## User:
  * Users can sign up, log in, and log out.
  * Users can use a demo log in to try the site.
  * Users can't use certain features without logging in.

# Core Features:

## Images:
* READ: Users can view all images on the website.
* CREATE: Authorized users can create images.
* UPDATE: Authorized users can update their created images and image details
* DELETE: Authorized users can delete their own image (Cascade Delete: image details, tags, and comments)

## Comments:
* READ: Users can view all comments on the website.
* CREATE: Authorized users can create comments on image posts.
* UPDATE: Authorized users can update their comments and comment details.
* DELETE: Authorized users can delete their own comment.

# Bonus Features:

## Tags:
* READ: Users can view all tags on the website.
* CREATE: Authorized users can create tags on their own images.
* UPDATE: Authorized users can update their own tags.
* DELETE: Authorized users can delete their own tags.

## Favorites:
* READ: Authorized Users can view all of their own favorited images/posts.
* CREATE: Authorized users can create favorites.
* UPDATE: Authorized users can update their favorites and lists that contain favorites.
* DELETE: Authorized users can delete their own favorites or lists .

## Search:
* READ: Users can view all items returned by search bar on the site.
* CREATE: Authorized users can create search filtered through tags or image name.

## AWS:
* CREATE: When authorized users create an image, the image should be placed in an AWS bucket, to add additional security and safekeeping for user input.
* UPDATE: When authorized users update an image, the image should be retrieved from AWS and updated.
* DELETE: When authorized users delete an image, the image should be deleted from AWS.
