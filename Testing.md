# Steps to test the application

## Phase I: Anonymous User

1. Navigate to the home page
2. Click on the button on the home that leads to the search page
3. Enter a game that you would like to get results for
4. Hit the button to get results for that game
5. The page should now populate with results. Click on one of them
6. You should now be at a details page. 
7. Repeat the previous steps, except this time use the search bar in the header.

## Phase II: Normal User

If desired, repeat the steps seen in Phase I once you've logged in. They should work as they did previously
You can also run through these steps using the users there were meant to be pre-made in the application. Registering new ones simply proves that the registration works.

1. Navigate to the home page
2. Click on the header text or on the link in the home page to log in. 
3. Register a brand new user (without Facebook). You can try not filling in certain fields, using the username of one of the users I should've already made, or not having matching passwords: None of these should work.
4. Once you've successfully logged in, use the home page button or click your name in the header (or the person glyphicon in the footer on mobile) to access your profile.
5. Add a comment to your profile. If you try refreshing the page, it should still be there.
6. Using the username search area, enter one of the known usernames (alice, bob, etc.). You should be navigated to their profile.
7. Write a comment on their profile. If you try refreshing the page, it should still be there. 
8. Follow that user
9. If you click on your name from the comment, it should navigate back to your profile. That user should now also be on your following list.
10. Go back to that user's page and unfollow them. If you know navigate back to your profile, that user should now be off your following list
11. Search for a game and navigate to its details page. 
12. Write a comment on that page. It should stay there upon refresh.
13. Add that game to your wishlist and gamelist. If you refresh, you should notice the game statistics of details page changing.
14. Repeat Steps 11-13 for two more games
15. Navigate back to your profile and click on your wishlist.
16. The games you've added should appear on that list
17. Go back to your profile and click on your gamelist.
18. The games you've added should appear on that list. Edit one of them 
19. Fill in the fields as you desire (namely, try setting the completionStatus to 'Beaten', 'Completed', or 'Mastered', and assign a Rating). Then, save your changes and go back to the gamelist
20. The changes you've made should be seen visibly one the game that you edited. 
21. Navigate to the details for the game you edited in your gamelist. If you set your completionStatus in a proper and gave a Rating, you should notice that the user statistics have adjusted according to your edits. 
22. Navigate back to your profile
23. Click on the button to go edit your profile settings
24. Make the changes that you desire and save them.
25. These edits should be made visible on your profile page. Once you've seen them, log out.
26. Register as a brand new user through Facebook. If this is not possible, use the pre-registered user that you previously wrote a comment.
27. If you log in through Facebook, you should notice that certain aspects of your profile were taken from your Facebook profile. Otherwise, you should notice the comment you wrote is still there.
28. Navigate to the user you previous logged in as. 
29. Write a comment on their profile.
30. Check their wishlist. You should see their wishlists, save for the buttons to delete aspects of it.
31. Do the same for the gamelist. Once again, you can't edit the list but you can see the data.
32. For this newly logged in user, add the game you edited for the previously logged in user to the gamelist. 
33. Navigate to your gamelist and edit the game you added so that it has a different rating from the one you gave before. Save the changes.
34. Navigate to the details page of the newly added game. You should notice that the rating has adjusted once again to account for the average.
35. Log out
36. Log back in as the first user you registered as and navigate to your wishlist.
37. Delete one of the games on your wishlist. It should be gone now, even on refresh
38. Click the button to delete the entire list. All of the games should be gone now.
39. Repeat steps 34-35 for the gamelist.
40. Navigate to the details page of the game you removed from your gamelist. You should notice that the user statistics have adjusted accordingly.
41. Go to your profile, then go to the area to edit your profile.  
42. Delete your user. If you try logging in again, the login should fail.

## Phase III: Admin User

If desired, repeat the steps seen in Phase II once you've logged in. They should work as they did previously. Also, before beginning, make sure you have loaded some Users, Games, and Usergames into the Database.

1. Navigate to the home page
2. Log in as the admin user (username: admin, password: admin)
3. Click on the eye glyphicon or the new button in the Home page to navigate to the Admin page.
4. Navigate to the page with the list of users. The page should populate with all registered users.
5. Click the button to create a new user. Fill in the form as you desire and then click Create User. It should now show up on the list.
6. Click the edit button for one of the users and make note of their userId (you'll need this later).
7. Make the changes that you desire and save them
8. Go back to the menu and repeat Steps 4-7 for the Game list and UserGame list. For the UserGame list, edit a usergame so that its userId matches that of the user you edited. Do note that you unfortunately cannot create UserGames on your own because of the initial bonding they have with the user and domain objects, though they can of course be edited and deleted. 
9. Logout and login as the user you edited.
10. Search for the game whose name you edited and go to its page. It should have some different data now.
11. Go to the user's gamelist. The UserGame whose userId matches yours should now appear in your list. 
12. Logout
13. Log in as the user you created. You should have the properties you provided previously.
14. Edit the url to forcibly navigate to the game you created earlier. It should have the properties that you submitted.
15. Go the your gamelist. The UserGame you created should be there.
16. Log out, then log back in as the admin
17. Try deleting a user different from the one you edited, and try deleting the userGame you edited.
18. Logout
19. If you try logging in as the user you deleted, it should fail.
20. Login as the user whose userGame you've deleted
21. Navigate to the user's gamelist. That userGame should be gone.

## Phase IV: Security

1. While logged out, use the search bar to navigate to a game that users have written comments on.
2. Try clicking on one of the users. You should notice that you'll be kicked to the login page
3. Try accessing any "profile" related pages. None of these should work
4. Try accessing any "admin" related pages. These shouldn't work either
5. Log in as a Normal User. 
6. Navigate to another user's profile
7. Try adjusting the URL so that you can get to the page where you can edit the other user's gamelist or profile information. This shouldn't work.
8. Try accessing any "admin" related pages. These shouldn't work either.