## Glossary
* **Admin:** The administrator of the project who evaluates the reported posts and who is responsible of management. 
* **Bio:** About section of a user.
* **Ban:** Prohibiting a user from using the app.
* **Follow:** A way for users to see other users' posts or posts that have related tags in their main page.
* **Guest:** The people visiting the app but not yet signed up.
* **Inappropriate Content:** Information or images that disturb users.
* **Notification:** Giving information about the actions that is happening on the app.
* **Main Page:** The page that welcomes users when they first opened the app. Users can navigate to other pages from main page.
* **Memory:** The reason a user posts. Users share their experiences and feelings by using posts.
* **Post:** A content which a user shared by using the app. This content can consists of place, time, pictures and tags.
* **Private Profile:** A user's page that can be viewed by other users if only the user give permission.
* **Profile Page:** A specific page for a registered user that includes her personal knowledge that she wants to share.
* **Public Profile:** A user's page that can be viewed by everyone.
* **Registered User:** The people who have signed up and verified their email addresses.
* **Report:** Informing against a content that may be inappropriate to the admins to be evaluated and deleted if necessary. 
* **Sign in:** Entering the application by providing the correct password and email. 
* **Sign up:** Creating an account via providing email, username, password to use the application not as a guest.
* **Tag:** Identifying another user or a topic about the post.
* **Terms of Use:** An agreement that user accept while signing up.
* **View:** How many times a post is seen by other users.



## 1. Functional Requirements

<details>
<summary>  <b>1.1 User Requirements</b>  </summary>

* **1.1.1 User Types**
  * **1.1.1.1 Registered User**
    * **1.1.1.1.1** Registered Users shall be able to fill their profile page with their information.
    * **1.1.1.1.2** Registered Users shall be able to create post, edit their own posts, comment on posts, like posts, save posts, report posts and registered users, and follow them and locations.
    * **1.1.1.1.3** Registered Users shall be able to view posts.
    * **1.1.1.1.4** Registered Users shall receive notifications about their interactions.
    * **1.1.1.1.5** Registered Users shall be able to sign in by using their username or email, and password.
    * **1.1.1.1.6** Registered Users shall be able to sign out.
    * **1.1.1.1.7** Registered Users shall be able to search and filter the posts.
  * **1.1.1.2 Admin**
    * **1.1.1.2.1** Admins shall be able to check on posts and registered users.
    * **1.1.1.2.2** Admins shall be able to revise reports of inappropriate content.
    * **1.1.1.2.3** Admins shall be able to ban registered users.
    * **1.1.1.2.4** Admins shall be able to remove a post.
    * **1.1.1.2.5** Admins shall be able to remove a comment in a post.
    * **1.1.1.2.6** Admins shall be able to message registered users.
  * **1.1.1.3 Guest**
    * **1.1.1.3.1** Guests shall be able to review the main page.
    * **1.1.1.3.2** Guests shall be able to view posts.
    * **1.1.1.3.3** Guests shall be able to search and filter the posts.
    * **1.1.1.3.4** Guests shall be asked to sign up for posting, commenting, liking, reporting, saving posts and following registered users and locations.
    * **1.1.1.3.5** Guests shall be able to sign up(1.1.2.1).
* **1.1.2 User Interactions**
  * **1.1.2.1 Sign Up** 
    * **1.1.2.1.1** Guests shall be able to sign up as a registered user via providing their name, surname and e-mail address, and choosing a username and password. 
    * **1.1.2.1.2** Guests shall be able to sign up via their Google or Facebook accounts.
    * **1.1.2.1.3** Terms of use must be accepted to sign up.  
  * **1.1.2.2 Sign In**
    * **1.1.2.2.1** Registered users shall be able to sign in with their username or e-mail address and password.
    * **1.1.2.2.2** There shall be a "Forgotten Password" option in case registered users forget their password.
    * **1.1.2.2.3** There shall be a "Remember Me" option to save login information in local.
  * **1.1.2.3 Guest Entry**
    * **1.1.2.3.1** Guests shall be able to enter the application without signing up. 
    * **1.1.2.3.2** Guests shall be able to filter and search to find interesting posts. 
    * **1.1.2.3.3** Guests shall be able to see a post if it is public. 
    * **1.1.2.3.4** Guests should sign up to be able to comment and like the posts. 
    * **1.1.2.3.5** Guests should sign up to be able to report a post.
  * **1.1.2.4 Creating Posts**
    * **1.1.2.4.1** Registered users shall be able to create posts by selecting a location or multiple locations. A location might consist of a point or a region on the map. 
    * **1.1.2.4.2** Registered users shall be able to allow location services to find their current location and add a story to it.
    * **1.1.2.4.3** Registered users shall be able to add pictures to their posts.
    * **1.1.2.4.4** Registered users shall be able to choose to share their posts via other social platforms after they create them. 
    * **1.1.2.4.5** Registered users should add date and time to their posts as they remember their memories. This date and time can be in the form as the registered user remembers it. They can be entered at the desired specific level.
    * **1.1.2.4.6** Registered users shall be able to tag other people to their posts.
    * **1.1.2.4.7** Registered users shall be able to tag their posts with specific topics.
  * **1.1.2.5 Viewing Posts**
    * **1.1.2.5.1** Users shall be able to view public posts on a location selected by them.
    * **1.1.2.5.2** Registered users shall be able to view the posts of the registered users, places and tags that they follow.
    * **1.1.2.5.3** For all posts there will be a counter that counts the views it receives.
  * **1.1.2.6 Searching and Filtering**
    * **1.1.2.6.1** Users shall be able to search for other registered users and locations.
    * **1.1.2.6.2** Registered users shall be able to search for posts posted at a spesific time and date.
    * **1.1.2.6.3** Users shall be able to filter posts based on location, date and specific labels.  
    * **1.1.2.6.4** Users shall be able to to see posts in different dates and times.
  * **1.1.2.7 Commenting and Liking Posts**
    * **1.1.2.7.1** Registered users shall be able to leave comments on the posts.
    * **1.1.2.7.2** Registered users should be able to reference other comments, posts, or registered users in their comments.
    * **1.1.2.7.3** Registered users shall be able to like posts of other people.
    * **1.1.2.7.4** Registered users shall be able to like comments under a post.
 * **1.1.2.8 Saving Posts**
    * **1.1.2.8.1** Registered users shall be able to save the posts that they like to easily access them later.
  * **1.1.2.9 Following**
    * **1.1.2.9.1** Registered users shall be able to follow the registered users with public profiles without sending request.
    * **1.1.2.9.2** Registered users shall be able to send follow requests to private profiles.
    * **1.1.2.9.3** Registered users shall be able to follow specific places.
    * **1.1.2.9.4** Posts from followed users or posts that contain the followed places or tags will show up on the registered user's main page.
    * **1.1.2.9.5** Registered users should send request to a private account to follow them.
    * **1.1.2.9.6** Registered users will be able to follow a private account only if the owner of the private account approves the follow request.
  * **1.1.2.10 Registered User Profile Page**
    * **1.1.2.10.1** Registered users shall be able to edit their bios and other information that is displayed.
    * **1.1.2.10.2** Registered users shall have a feed to display their activities.
    * **1.1.2.10.3** Registered users shall be able to choose whether the profile page will be accessible to other people and to which extent.
  * **1.1.2.11 Notification**
    * **1.1.2.11.1** Registered users shall be notified when they come across a place that is registered in the app's database. (You are passing by Mithat Alam Film Merkezi).
    * **1.1.2.11.2** Registered users shall be notified when the anniversary of a certain event comes near. 
    * **1.1.2.11.3** Registered users shall be notified for an upcoming or a past event nearby including a contact. 
    * **1.1.2.11.4** Registered users shall be notified in the case that they are not too active on the app on a regular basis.
    * **1.1.2.11.5** Registered users with private account will receive notification when they receive a follow request.
    * **1.1.2.11.6** Registered users shall be notified when someone starts to follow them.
    * **1.1.2.11.7** Registered users shall be notified when someone likes their posts.
    * **1.1.2.11.8** Registered users shall be notified when someone comments on their posts.
  * **1.1.2.12 Reporting**
    * **1.1.2.12.1** Registered users shall be able to report Registered users, posts, or comments that they seem inappropriate.
    * **1.1.2.12.2** Report of an inappropriate content shall notify admins.
</details>

<details>
<summary><b>1.2 System Requirements<\b></summary>

* **1.2.1 Sign Up**
  * **1.2.1.1** Guests should be able to sign up via Google or Facebook accounts.
  * **1.2.1.2** System shall request name, surname, e-mail address, username and password from guests who sign up.
  * **1.2.1.3** Users shall verify their email addresses after signing up.
* **1.2.2 Sign In**
  * **1.2.2.1** Registered users should be able to sign in via Google or Facebook accounts.
  * **1.2.2.2** System shall request username or e-mail address and password from registered users who sign in.
  * **1.2.2.3** There should be a "Forgotten Password" option.
    * **1.2.2.3.1** System should request registered user's username or e-mail address. Then, system should send an e-mail to reset the password.
  * **1.2.2.4** There shall be a "Remember Me" option to save login information in local.

</details>

## 2. Non-Functional Requirements

<details>
<summary><b>2.1 Privacy<\b></summary> 

* **2.1.1** Registered users shall be granted with many options to ensure privacy.
  * **2.1.1.1** Registered users shall be able to choose for whom their activities will be visible to. 
  * **2.1.1.2** Registered users shall be able to choose the permissions granted to the app such as tracing one's location and so on.
* **2.1.2** Users shall be informed about our privacy policy.
  * **2.1.2.1** There will be a users' agreement (privacy policy) page related to our privacy policy.

</details>
<details>
<summary><b>2.2 Security<\b></summary>

* **2.2.1** The user passwords should be encrypted in the database.
  * **2.2.1.1** User passwords should be at least 8 characters long and should contain at least 1 uppercase letter, 1 number, 1 symbol. 
  * **2.2.1.2** User passwords should not contain the registered user's username.  
* **2.2.2** A verify email should be sent to the registered user if password change is requested. Until the registered user verifies the change, the password should not be changed.
* **2.2.3** Admins should change their passwords every 180 days. This should be reminded to the admin via email. 
* **2.2.4** After 4 unsuccessful password entries, the registered users should verify that it was them by clicking the verification link sent to them via email. 
   * **2.2.4.1** Until the verification is done, the registered user can't enter the app. 
   * **2.2.4.2** After the verification, the registered users should reset their passwords. 
  
</details>
<details>
<summary><b>2.3 Database<\b></summary>

* **2.3.1** Registered users' data shall be stored in database.
* **2.3.2** Registered users' passwords shall be stored encrypted in database.
* **2.3.3** Registered users' activities shall be stored in database.

</details>
<details>
<summary><b>2.4 Availability<\b></summary>

* **2.4.1** There should be a web interface for the project.
  * **2.4.1.1** Known web browsers(such as Chrome, Opera, Firefox, Microsoft Edge, Safari) should support the web site.
* **2.4.2** There should be a android-based mobile app for the project.
  * **2.4.2.1** Newer than Android x.x.x should support the mobile app.
</details>
<details>
<summary><b>2.5 Performance<\b></summary>

* **2.5.1 Response Time**
    * **2.5.1.1** Response time shall be short enough not to harm interactivity. Exact limits will be determined.
    * **2.5.1.2** Reducing the response time for users(1.1.1.1) should be prioritized over others. 
* **2.5.2 Maintenance**
    * **2.5.2.1** Registered users shall be informed about content and time of the maintenance as early as possible.
    * **2.5.2.2** Measures shall be taken to shorten the downtime as much as possible.

</details>