## Week of February 19th

_Reading week, no team meeting with Hareeme._

| Member  | Task   |
|------------|------------|
| Anthony Mirza | Worked on <US 02.01.01> Scan QR code to Check into Event. Chose CameraX and Firebase ML Kit libraries (as opposed to ZXing library) to use for scanning QR code. Began integrating libraries into app for scanning functionality. |
| Cameron Jubinville| added image database uploading / downloading. worked on event creation in the database as well as ui page |
| Johnson Trinh | Working on homescreen UI/implementation of the buttons to notification, create events, join events, and profile.
| Zongxin Liu | Worked on <US 04.07.01> and create Profile Creation page. Used ImagePicker Library from GitHub to allow users to upload profile pictures from their phone gallery or camera. Created the main page for the Administrator. Began to display the default picture and upload the new picture to database |
| Tolu Lajide | Worked on US 01.02.03 and created the QR code and QR manager class to generate QR codes that create QRcodes that are encoded with the event id of the event to which it refers. Used ZXing libraries to implement this |
| Max Ritchie | Worked on creating the classes (Profile and ProfileTable) around interacting with the Profile table in the Firebase db. created a method to generate and store a unique device identifier in the local storage which we'll use to identify the user.  |

***

## Week of February 26th

_Notes from February 28th team meeting_

**Project part 1 feedback**
* Everyone corrects the user story number for their specific role on the issues page to match the numbering of user stories as per eClass.
* If your issues appear on the halfway checkpoint wiki page, update that as well.
* For your role, update the reference number in Figma (storyboard and Mockup) and add labels to the arrows of your part.
* Add acceptance criteria for all the issues in our GitHub repo.

**For project part 3 code base deliverable**
* Merge your branch to the Main branch when you think your part is okay. Whenever you finish a function or method, you can merge it into your own branch repo. 
* Add comments as per the project part 3 description on eClass
* Run tests (I guess we can write some unit tests for important methods) and later we can do UI testing when everyone sort of finishes their parts.

**For next week** 
* UML
* Update CRC card
* Finalize Figma (add the new requirement) and upload the pictures to GitHub.
* Finalize app prototype to demo.

| Member  | Task   |
|------------|------------|
| Anthony Mirza | Continued to work on <US 02.01.01> Scan QR code to Check into Event. Was able to get the camara feed running but ran into an issue where the camera was not scanning for barcodes. Worked primarily on debugging the issue and looking for another potential library to use for the app's barcode scanning functionality.
| Tolu Lajide | Continued to work on my assigned tasks. Started testing the QRCode class. |
| Max Ritchie | Completed profileTable, created a general app service in which we centralize all of the data throughout the activities within the app. Created a loadingScreenActivity as the first screen which initializes the database connectors and profile for later use throughout the app. Created a InitalSetupActivity to prompt the user for their name if their device does not match a profile in the database, after entering their name, it creates a profile object in the database and initializes the app.|
| Zongxin Liu | Completed the profile editing page and functionalities. I successfully displayed the default picture and upload the new picture to the database. Finished the fragment which shows the event details and a button to sign up. After scanning the QR code, this fragment will be created and popped up.|
| Cameron Jubinville | Worked on Creating the event creation page and hooking up events to the database |
| Johnson Trinh | Working on homescreen UI/implementation of the buttons to notification, create events, join events, and profile. Also working on notification page.|


***

## Week of March 4th

_Notes from March 6th team meeting_

**For our next team meeting (March 13th)**
* Must demo our prototype to Hareeme. All group memebers must be there!

**For Project Part 3 due date**

* Deadline is 4 pm on Friday. Cannot make significant changes in the GitHub repo after this time.
* Minor changes to project after 4 pm is fine.
* Need to have the documentation for the part we finished.
* Have someone enter real data into app. 
* Do testing for prototype.
* UML diagram deliverable needs to be completed.
* Need to write Javadoc for the project as well as provide comments throughout code base.
* How will our group determine that we've achieved half-way checkpoint? Use hour estimates as well as the ratio of issues closed to total issues!

| Member  | Task   |
|------------|------------|
| Max Ritchie | Refactored ImageTable to EventPosterImageHandler and ProfilePictureHandler with a BaseImageHandler class between them. I extracted the database handling code from Event and put it in EventTable. Refactored EventTable and ProfileTable to share a generic Table class with a generic callback interface to handle asynchronous database transactions. I then refactored Event and Profile to have a shared DocumentSerializable class to help with generic handling and serialization to upload and download to and from the database. I created tests for ProfileTable and ImageTable. I created javadocs comments for the entirety of the database package. I updated the usage of the tables to properly handle asynchronous operations while being thread-safe. I then created a RecyclerViewAdapter "EventAdapter" and the respective ViewHolder so we can list out events as cards. This also involved me creating an event card layout file. I modified the loading behaviour of the app to handle loading all the events that is associated with the current user while being thread safe and timing the UI transitions to after each fetch operation is finished. I also modified the MainActivity to include an app name at the top, as well as changed the notification and profile buttons to be icons rather than regular buttons with text. I also embedded a new material theme into the app that was generated at [Material Theme Builder](https://material-foundation.github.io/material-theme-builder/). I also cleaned up and organized our classes to logical packages within our project instead of every activity just being in the root folder. |
| Zongxin Liu | Updated Storyboard and Mockup, added new requirements to the GitHub issue page. Created UML diagram for the model classes, and activity class.|
| Anthony Mirza | Was able to somewhat complete <US 02.01.01> Scan QR code to Check into event. Used an external library based on ZXing library. Scanner was functional and scanned QR codes, but was not checking an attendee into an event. Cameron took over this task and was able to achieve basic functionality for checking in. I also assisted in <US 01.01.01.b> As an organizer, I want to create a new event and generate a unique QR code for attendee check-ins. I also updated all the organizer's user stories in the GitHub issues by renumbering them and writing acceptance criteria for each one as well. I created and uploaded the Javadoc deliverable onto the GitHub wiki.|
| Tolu Lajide | Completed the QRCodeManager. Connected the view event info method to the event info fragment so <US 01.07.01> is complete. Included the Java Docs. <US 01.01.01.b>  is completed. Created the view/share qr codes page and the generate qr codes page. Updated all the crc cards and included new ones for all the new classes.  |
| Cameron Jubinville | Helped create basic functionality for Image Database and Firebase Integration, added the EnterEventActivities activity which allows a user to enter in information of their activity (featuring a date/time picker), created an upload poster activity allowing a user to upload straight to firebase, created a generate qr code activity which allows a user to save and generate qr codes. Changed main app data storage to allow use of cached events/images when creating things. Also allowed the app to store the user's joined/hosted events for quicker loading. Added a function which allows a user to grab from Image Database and easily put into an Image View. Refactored/tested QRCode, QRCode Manager to be easily read with Enums. Debug/minorily rewrote the QRCode Scanner Activity allowing the qr codes to be properly scanned and linked. Added the ViewEventDetails and EventSignUp Activities which allow users to get info on an event and check in. Wrote javadoc documentation for Event,Profile,MainActivity etc. Redid mainActivity xml to fit properly in the phone's screen. |
| Johnson Trinh | Implemented homescreen UI/implementation of the buttons to notification, create events, join events, and profile for both with and without BottomScreenView. Updated the figma (storyboard and Mockup) and stories in issues to match the number for admin, and assisted in updating to match halfway checkpoint. Update and track progression on project backlog|

---

## Week of March 11th

_Notes from March 13th team meeting_

We finished the Demo
Delegated the task for the next 3 weeks for project part 4
| Member  | Task   |
|------------|------------|
| maximum-maxness  | Implemented the default profile icon generation through custom java canvas code. The same bitmap is generated every time for a given name, that is to say that it is repeatable between creation calls for the same name. In order to embed the default profile image, and display it throughout the app I completely reworked how the images are loaded from the database and loaded into imageViews from the database so that they use bitmaps that we can store within each event and profile. This allows us to use the default profile image instead of one that is stored in the database if nothing is stored within the database.  |
| jubinvillecameron  | Created notifications database, all events have notifications / announcements. Redid database functionality and added capability to grab multiple files from the database. Created UI for all notification type things, as well as created a recycler view for notifications/announcements and made the notification page |
| Anthony-Mirza  | Created multiple initial unit and intent tests for our prototype. Tested that the QR code scanner accessed the camera only when the user accepted camera permissions. Ran into some issues when testing the app's behavior after denying permissions. After extensively searching I found out that it was impossible to programmatically deny system permissions via intent testing in Android Studios. Successfully tested that user's profile was correctly initialized upon starting up the app for the first time. For profile picture uploading, I found out through a failed test that the class handling this responsibility was was not throwing a storage exception when it should after receiving an invalid picture URI.   |
| Galvinn & J6249  | Created Successful_Checked_In_Activity.java with layout file: checked_in_page.xml. Asked for the user to allow the app to have access to the location. and successfully get the user's last known location.Implemented the checkbox functionality to either share this location or not. Wait for 3 seconds and automatically Direct the user after they do not allow permission to the event details page 	• Only when you allow permission, then when you choose to share location. Add a method in Event: Reach Maximum capacity, return false if Max is reached; Use this method to check if max capacity is reached, if it is reached, go back to home page directly. Changed the method check_in in Event class, pass in the longitude and latitude as well, changes the type of the attendees to HashMap<String,HashMap<String,Double>>|
| AfkShadow  |  Created first iteration of bottom bar views. The view consists of "home" button which leads to home screen, "explore" button which leads to all events, and "organized" button which leads to all events you have created. Implemented using activities so took a while to load. Cleaned up the UI of the old version of home screen. |
| toluLajide  |  Started working on the edit event functionality. Created the Event Menu Activity to link to other organizer actions and pages. Created the Preview Event Activity for the organizer to see what the event would look like to the attendee before they create the event (this page was later discontinued. Reworked the create event functionality to operate smoother). Created the Access QR codes page to allow the organizer share qr codes to other devices. Implemented a swiping functionality to move between qr codes.|

---

## Week of March 18th
| Member  | Task   |
|------------|------------|
| maximum-maxness  | Optimized event created by ensuring that any created events are added to a user's 'hostedEvents' list on the database. Added testing for ProfileImageGenerator. Added the profile image to the MainActivity. Added support for tracking a user's 'interested' events. Finished BottomBarView to have home, explore, scan, organize and profile, and linked to all relevant fragments and activities. |
| jubinvillecameron  | Redid how Images are handled in the database, adding a new class which tracks every single image and upload date. Then did the entirety of the admin page, allowing the user to query through all profiles, events, pictures and allows them to delete them. Made Recycler views for them all which update as you swipe down the page to make sure that we don't just download every single object from the database. |
| Anthony-Mirza  | Implemented functionality for the organizer to view a list people who have checked into their event as well as viewing a list of people who have signed up for their event. Clicking out of the page and clicking back on it updates the list with the most recent data from the firebase. In summary, I completed issue #41 and #98. |
| Galvinn & J6249  | Show a map using Open Stree View library with attendees who is willing to show their location when checking in. Finished issue: <US 01.08.01> As an organizer, I want to see on a map where users are checking in from. Also finished issue # 158: Get a list of Registered Users (Interested) in the Event Document |
| AfkShadow  | Display events on home screen: Know future events and current events As an attendee, I want to know what events I signed up for currently and in the future. On the home page, there is a list showing the event the user signed up for as upcoming event. Make event activity functional, tapping will go to event and show event details: Browse Event Poster and Details (user). As an attendee, I want to browse event posters/event details of other events. Have a page where all the events are displayed User can click on one event and see the event details.  |
| toluLajide  | Fixing bugs on the edit event functionality. Created a hamburger menu for the Event Menu Activity to link to other organizer actions. Created the milestones class and the View Milestones Activity to display 4 pre-set milestones|

---

## Week of March 25th
| Member  | Task   |
|------------|------------|
| maximum-maxness  | Reworked the entering event details and uploading event poster workflow. Merged the UploadPosterActivity into the EnterEventDetailsActivity. Embedded the EnterEventDetailsAcivity inside of the organizer event menu. Removed the GenerateInfoCheckinActivity and embedded QR generation inside of the Event. |
| jubinvillecameron  | Added Push notifications as well as outside servers ran through google cloud which allows us to send http requests to the server, so we can handle fire base messaging. Notifications were then revamped since we have a easier way to handle notifications. Notifications are now handles by taking the payload firebase notifications gives us then creating notification classes then uploading it all to the database. Firebase messages can be sent to both users as well as groups, with groups being organized by topics and users simply being sent messages by their messaging token. |
| Anthony-Mirza  | Completed major UI revamp for the organizer event menu. Integrated a circular progress bar to display the number of attendees an event had as well as created an animation to beautify the progress bar. Also, began creating more unit test for important model classes such as profile, event,  milestone, etc. I also wrote some initial documentation for some classes I created or refactored. |
| Galvinn & J6249  | Beautify the map displayed by making the marker bigger. Added a method in the Successful_checked_in_Activity.java (after scanning the QR code) to check if the maximum is reached, if it is reached, it will show a message and go back to the previous page. Create the Event Card View for ogranizer.|
| AfkShadow  | Implement interested in event feature: Sign up for an Event, As an attendee, I want to sign up to attend an event from the event details (as in I promise to go). See the event details and click on a button to sign up. After signing up, the event will appear in the upcoming event list in user home page. Lots of debugging for events to show up properly.  |
| toluLajide  |  Reworking and Fixing bugs in the milestone functionality and auto-generated notifications that will be sent when the app is opened in the LoadingScreenActivity and a milestone has been reached (this still has some bugs).|

---

## Week of April 1st
| Member  | Task   |
|------------|------------|
| maximum-maxness  | Converted EventViewDetails into a BottomSheet on the MainActivity. Fixed bugs with check-in regarding location and updating profile event lists. Reworked the ViewEventDetails UI using all of the Google Material Design components and guidelines. Made the ViewEventDetails popup upon a successful scan of either an event check in or event info qr code. Embedded an 'mark as interested' option into the ViewEventDetails fragment for supporting event info qr codes and the explore page. Expanded the EventAdapter class to support horizontal scrolling lists. Refactored event and profile fetching functionality throughout the app into 'Fetcher' classes to make it easier to implement 'refresh' functionality while removing a bunch of duplicate code. Implemented equals and hashcode methods in event in order to support proper comparisons within ArrayLists. Added SwipeRefreshLayouts in Explore and Home page fragments. Overhauled the ImageView cropping methods to support horizontal aspect ratios. Implemented the HomeView fragment to show today's events as well as future events. Implemented full screen dialog for User notifications on the home view. Implemented a bottom sheet dialog for Event notifications. Reworked profile view to be inline with Material design guidline standards (and fixed horizontal scrolling). Reworked organizeview and exploreview to adopt material guideline standards for consistency. Reworked event cards to adopt material guideline standards so that everything is properly displayed and scaled. Added testing coverage for ProfileTable, EventTable and DeviceIDManager. Extended the 'reuse qr codes' functionality to support both checkin qrcodes as well as event info qr codes. Reworked how events are queried in the database when a QR code is scanned to utilize the checkin qr and eventinfo qr strings instead of the rudimentary event id lookup approach we had before (this was necessary for reusing qr code functionality). Created all UML diagrams. |
| jubinvillecameron  | Did milestones, created a database for them as well as created new ways of handling how they are generated and synced with notifications to make sure that they are properly given once the given milestone happens as well as allowing them to give push notifications. Fixed bugs with notifications and their adapters in code (such as soonest notifications not showing up in the adapter) Also fixed admin pages having bugs, regarding deletion and how they looked. Helped create enw adapters for notifications, so we can have differences between the attendee event notification page and the organizer's|
| Anthony-Mirza  | Created a page to view the current milestones an event achieved in real time. This involved fetching the most recent version of the event object and checking if it had satisfied certain conditions to be eligible for a milestone. I also wrote multiple comprehensive unit tests for the QR code and notifications classes, along others too. I also wrote intent tests for various components of the app's UI and assisted Galvin with UI testing difficulties.|
| Galvinn & J6249  | Implemented swipte down to refresh. Beautify the UI for Profile Fragment, modify the event Card a bit. Created Test for MainUI intent (navigation among the bottom bar. Created test for EventCreation UI. Write javaDoc comments. |
| AfkShadow  | As an organizer, I want the option to reuse an existing QR code for attendee check-ins and implement main UI page, both with assistance of Max. After the organizer selects the next button on the event poster uploading page, they're taken to another page where they're prompted to either scan and reuse an existing QR code or to generate a brand new one to use for attendee check-ins. The organizer selects to scan and reuse an existing QR code. The organizer is prompted to scan the existing QR code with their phone's camera. The user scans the QR code. Upon success the organizer confirms their choice and continues with the event creation process. Can scan any new QR code for both info and check in. Assisted in UML and bug fixing.|
| toluLajide  |  Did unit tests on profile and events classes and did testing on the admin functionalities. Helped refactor how milestones worked on LoadingScreenActivity and improved UI on ViewMilestonesActivity.  Did unit tests on profile and events classes. Tested the administrator functionality  |