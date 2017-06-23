To access the prototype, you can download the release tagged as "projectv0.1" and run it locally by using "project-serv.js" as the javascript file to use in the Node configuration. To navigate to the prototype, first click the link labeled Project, then click the link to continue to the login page.

Currently the prototype supports logging in, registering a user, navigating to your own or other user's profile pages, commenting on other people's profile pages, searching for video games using the API, adding video games to your wishlist, deleting games from your wishlist (or deleting the whole wishlist), and viewing other user's wishlists. 

Despite appearing in the views, the following functions are not yet supported:
* Managing a gamelist (the main point of this project, will be used to manage a person's game collection and the progress they've made on various games, though the wishlist is a good enough starting point to then complete this segment)
* Commenting on game descriptions

In addition, games can be added to a wishlist multiple times, and general navigation is more cumbersome than it could be. These aspects will be fixed in the final release. I also intend to add the ability to follow other users to give better connections with users, though managing comments will be enough for user-to-user relations for this prototype.

To test this prototype, try performing the following:
1. Register a new user
2. Go and edit the profile page to your liking in the settings
3. Search for a game using the API
4. Click on the game you desire and check its expanded description
5. Add the game to your wishlist
6. Copy your profile url, then logout
7. Register another user
8. Repeat steps 2-5
9. Use the url you copied and navigate to the first user's page.
10. Comment on their page
11. View their wishlist
12. Click on the comment you wrote and return to your profile page
13. Logout
14. Log in again as the first user
15. Click on the newly written comment by the 2nd user to navigate to their profile
16. Repeat steps 10-13
17. While logged out, try navigating to some of the other pages by adjusting the url.

As you will see, these user-user and user-domains have been set up. In addition, general security has been added in that passwords are encrypted, certain private features in a user's profile are hidden depending on the currently logged in user, and some pages can't be navigated to when the user is not logged in. This prototype may be updated in order to quickly add following of other users or to improve the navigation as needed.