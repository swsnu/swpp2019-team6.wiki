# Tripplannet
_Requirments and Specification Document_

# Revision History
* Rev. 1.0 2019-10-06 - initial version

# Project Abstract

**Triplannet** is a service that helps users to organize, search, and share plans for a trip. Our service provides a simple drag and drop UI when users build plans, and this can reduce users’ inconvenience greatly. Users don’t have to tackle with typing schedules using their small mobile devices, instead they can work with PC and edit small details with their phone. Of course, our consistent, simple UI for any devices will make it quick and convenient for users to build and read trip plans anytime, anywhere. In addition to providing such a power planner, users can share and edit plans with fellow travelers. Users can add their friends as collaborators, discuss and build their plan together. They can even share trip plans with people over the world, as **Triplannet** provides a community for travel lovers where they can share their successful trip plans. Users don’t have to make a trip plan from scratch. Instead, they may find a popular plan for a specific region or mood in our community, copy it and edit the plan to match his or her own taste. Our recommendation algorithm helps users to find plans that match users’ keyword. Users can also use our service like a blog posting, as **Triplannet** allows users to attach descriptions and photos to their plan.  
You don’t have to use multiple apps or different environments to arrange all the things regarding a single trip. **JUST USE Triplannet!**

# Customer
In General, people who wants to make a readable trip plan alone or together, and keep own travel diary while traveling will use this site.

Specifically, we expect people who already have plan roughly, who wants to make a readable trip plan with a simple block design. Also who wants to share and edit trip plan easily with fellow travelers can use this site. People who don’t have rough plan can also make a plan by searching, and forking other people’s plan. 

# Competitive Landscape
There are several apps related to making trip plans. Triple, Travel Note, TripAdvisor are some of them.

* Triple
  - Platform for overall trip-planning providing trip-related information(flight, hotels, spots) with practical ones like currency, language of the target city additionally.
  - Place recommendation such as landmarks and restaurants based on map.

* Travel Note
  - Platform for recording and sharing travel experiences with others using tags.
  - Concentrating on recording travel experiences, not able to construct trip plans.

* TripAdvisor
  - Provides overall trip-related information like activities, hotels, restaurants, flights.
  - Having lots of active users, thus providing actual community with users all around the world.
  - Not good for making plans for trip, actually concentrating on providing social network community that users can collect information and communicate with others based on their experiences.
  - Too complicated app with too much features, which is not suitable for the users trying to making plans only.

# User Stories
### Feature 1. Accessing to main page (Sprint 2)
* Scenario: A user wants to main page to start the Tripplannet service
* Acceptance Test:
   - Given: A user open the web browser connected on internet
   - When: A user types ‘www.triplannet.com’ (to be fixed later) and presses enter key.
   - Then: Tripplannet’s _login page(page 1)_ shows up. 
* Exceptions:
   - The server for Tripplannet does not work for some reasons

### Feature 2. Sign up for a new account (Sprint 2)
* Scenario: A user wants to sign up for Tripplannet service as a new user. 
* Acceptance Test:
   - Given: A user is at main _login page(page 1)_
   - When: A user clicks ‘Sign up’ button at the _login page(page 1)_
   - Then: A users moves to _‘Sign up’ page_(to be added).
* Exceptions:

### Feature 3. Logging in (Sprint 2)
* Scenario: A user wants to log in to Triplannet website, as Triplannet service requires all users to login.
* Acceptance Test:
  - Given: The user is not logged in and is on the _login page(page 1)_.
  - When: The user fills in email and password and presses submit button
  - Then: Login succeeds, and the user is redirected to the _explore page(page 2)_.
* Exceptions:
  - When the user gives wrong email or password, then login fails and the user stays on the _login page(page 1)_.
  - When the user tries to access service pages that needs login typing url manually, then the user is redirected to _login page(page 1)_.

### Feature 4. Creating a new plan (Sprint 2)
* Scenario: A user wants to make a new plan using our service.
* Acceptance test:
  - Given: The user is logged in and on my _travel page(page 2)_
  - When: The user clicks ‘create a custom plan’ button
  - Then: The user is redirected to create _travel schedule page(page 5)_.
* Exceptions:
  - When the user is logged out in another tab, then the user is redirected to the _login page(page 1)_.

### Feature 5. Editing an existing plan (sprint 3)
* Scenario: A user wants to edit an existing plan.
* Acceptance test:
  - Given: The user is on _travel schedule detail page(page 6)_, and the user is the author of the plan.
  - When: The user clicks ‘Edit’ button on the top block of the plan.
  - Then: The user is redirected to _create travel schedule page(page 5)_, which includes items and settings for existing plan.
* Exceptions:
  - When the user is not the author of the plan, then ‘Edit’ button is disabled.

### Feature 6. Setting an travel period(sprint 3)
* Scenario: A user wants to set the period of a trip when making a plan for it.
* Acceptance test:
  - Given: The user is on _travel settings page(page 7)_.
  - When: The user clicks ‘Edit’ button on the box at top, changes ‘period’ value on the pop-up box and press ‘confirm’.
  - Then: The value of a header box for each day is changed according to new travel period setting.
* Exceptions:
  - If the user already has some items in the plan and changes the trip period, then the items on ‘Day N’ are still in ‘Day N’ even though its date changes.
  - When the user tries to shorten the period so that some items in some last days cannot be mapped to new days, then the user will be alerted with the message ‘Items in day a~b will be deleted. Are you sure?’ after clicking ‘confirm’.

### Feature 7. Adding an item to the plan(sprint 3)
* Scenario: A user wants to add a new item to the plan.
* Acceptance test:
  - Given: The user is on _create travel schedule page(page 5)_.
  - When: The user drag and drops an icon below the page to somewhere in the schedule.
  - Then: The icon converts to to block and occupies one line of a plan at the location where it was dropped. The type of a block is decided by what kind of an icon the user dropped.
* Exceptions:
  - When the user didn’t drop an icon at proper location(e.g. outside of the schedule section), then nothing should happen.

### Feature 8. Deleting an item from the plan (Sprint 3)
* Scenario: A user wants to delete an item from the plan.
* Acceptance test:
  - Given: The user is on _create travel schedule page(page 5)_.
  - When: The user drag and drops an item block to the trash can below the page.
  - Then: The user is alerted with a pop-up, and if the user presses ‘confirm’ the block is delete from the schedule.
* Exceptions:
  - When the user presses ‘cancel’ on the pop-up, then the block should be on its original location.
  - When the user drag and drops an icon to the trash can, then nothing should happen.

### Feature 9. Rearranging the order of items on schedule (Sprint 4)
* Scenario: A user wants to change the order of items on schedule.
* Acceptance test:
  - Given: The user is on _create travel schedule page(page 5)_ and some items are on the schedule.
  - When: The user drag and drops the item to the location that the user wants the item to be located.
  - Then: The location of the item is moved to where it was dropped, and other items are pushed accordingly.
* Exceptions:
  - When the user didn’t drop an icon at proper location(e.g. outside of the schedule section), then nothing should happen.

### Feature 10. Changing the title of an item block (Sprint 4)
* Scenario: A user wants to change the title of an item block
* Acceptance test:
  - Given: The user is on _create travel schedule page(page 5)_ and a target item block is on the schedule.
  - When: The user clicks the title of an item block and types in the title the user wants.
  - Then: The title of the item changes as the user typed in.
* Exceptions:
  - When the title of the item block is left blank, then the title of the block should not change. (title should not be blank)

### Feature 11. Adding a location information to an item block (Sprint 4)
* Scenario: A user wants to add a location information to an item block.
* Acceptance test:
  - Given: The user is on _create travel schedule page(page 5)_ and a target item block is on the schedule.
  - When: The user clicks ‘Map’ button of the item block and types in location name that user is planning to visit in a search box. The search box is connected to Google Maps service and provides google map search. The user clicks the exact place he or she was searching for.
  - Then: The location information and nearby map for the location is added to the item block.
* Exceptions:
  - When the user clicks ‘X’ button when searching, then the search box is closed and no information should added.
  - When the user clicks ‘map’ button of the item block that already has location information and map, these should be replaced with new result of the recent search.

### Feature 12. Adding a memo to an item block (Sprint 4)
* Scenario: A user wants to add a memo to an item block.
* Acceptance test:
  - Given: The user is on _create travel schedule page(page 5)_ and a target item block is on the schedule.
  - When: The user clicks ‘Memo’ button of the item block, types in some text on the pop-up, and clicks ‘confirm’.
  - Then: The memo is added to the item block.
* Exceptions:
  - When the user clicks ‘cancel’ after some modification happened, the user should be alerted with the message ‘Changes will be lost’.

### Feature 13. Adding pictures to an item block (Sprint 4)
* Scenario: A user wants to add pictures to an item block.
* Acceptance test:
  - Given: The user is on _create travel schedule page(page 5)_ and a target item block is on the schedule.
  - When: The user clicks ‘Picture’ button of the item block, attaches pictures on the pop-up, and clicks ‘confirm’.
  - Then: The pictures is added to the item block.
* Exceptions:
  - When the user clicks ‘cancel’ after some modification happened, the user should be alerted with the message ‘Changes will be lost’.

### Feature 14. Adding collaborators (Sprint 5)
* Scenario: A user wants to add collaborators for a specific schedule.
  - Given: The user is on _travel settings page(page 7)_, and will-be collaborators is signed up for Triplannet.
  - When: The user types in the id of a will-be collaborator, and clicks the exact account he or she was looking for.
  - Then: The user will be alerted with a message ‘add ~~~ as a collaborator’, clicks ‘confirm’ button, and then the added user would have authority to edit this schedule. This schedule will also be showed in _my travel page(page 2)_ of collaborators.
* Exceptions:
  - When the user types in an id that doesn’t exist, then no results will be suggested for user account.

### Feature 15. Change visibility of existing plan (Sprint 5)
* Scenario: A user wants to change visibility of the plan from private to public or vice versa
* Acceptance Test:
  - Given: A user is at ‘plan’ tab of the schedule page.
  - When: A user clicks ‘Setting’ button on the top of the schedule page. 
  - Then: A user moves to ‘Setting’ tab, being able to change the visibility feature of the plan.
* Exceptions:

### Feature 16. Searching for plan (Sprint 5)
* Scenario: A user wants to search for the other people’s plan
* Acceptance Test
  - Given: Logined user on some page (all pages have search tab)
  - When: User put the search keyword on the search tab, and click the search icon
  - Then: User move to _travel search page(page 4)_ with list of preview of other people’s travel plan or post, which is sorted by correlation with keyword, recentness and popularity
* Acceptance Test
  - Given: Logined user on some page (all pages have search tab)
  - When: User put the search keyword
  - Then: User can see a search preview just below the search tab
  - When: User click ‘tag of the plan’ among the list of preview
  - Then: User move to _travel search page(page 4)_ with list of preview of other people’s travel plan or post, which is sorted by correlation with keyword, recentness and popularity

* Exceptions
  - When a user click search icon without putting keyword on search tab, then the user will see a plans with a highest popularity.

### Feature 17. Searching for a User (Sprint 6)
* Scenario: A user wants to search for other user who have interesting travel plans
* Acceptance Test
  - Given: Logined user on some page (all pages have search tab)
  - When: User put the search keyword
  - Then: User can see a search preview just below the search tab
  - When: User click other user among the list of preview
  - Then: User move to _user travel page(page 3)_ of chosen user, with list of plan previews
* Exceptions
  - When the search keyword is not appropriate, then there can be no user on the list of preview, just places.

### Feature 18. Watching other people’s plan (Sprint 6)
* Scenario: A user wants to watch other people’s plan with detail
* Acceptance Test
  - Given: User is on _travel search page(page 4)_ or _user travel page(page 3)_
  - When: User click the preview of plan among the list
  - Then: User move to _travel schedule detail page(page 6)_ of corresponding plan.
* Excpetions

### Feature 19. Fork other people’s plan (Sprint 6)
* Scenario: User want to store, and edit other people’s plan
* Acceptance Test
  - Given: User is on the _travel schedule detail page(page 6)_ of other people’s plan
  - When: User click the ‘Fork’ button
  - Then: Corresponding plan will forked, so that user can watch it on _my travel page(page 2)_. There would be no page move for the fork.
* Exceptions
  - When the user click the 'Fork' button for plan which is already forked, then alert "already forked". 

### User stories to be expanded for future sprints
- When more than 2 users edit the same plan at the same time
- When a user writes a comment for other users' plans
- when a user is on other user’s _user travel page(page 3)_
- when a user tries to change his or her user information

# User Interface Requirements
## Story Board
![Story Board](https://user-images.githubusercontent.com/44163510/66252330-411be000-e795-11e9-8a85-f89ead5532bf.png) 

- All pages can go to `Login Page` when click the logout button
- All pages except login page can go to `Recent schedule page` when click the top left icon button

## Pages
![Login Page](https://user-images.githubusercontent.com/44163510/66252372-c56e6300-e795-11e9-9a47-a71507edf296.png)

- The world map is moved toward right side repeatedly.
- When a user clicks `Sign up`, this page would ask the user `email`, `password`, `nickname`.
- Login feature connected with social service like Google+, Facebook will be added.

![My travel Page](https://user-images.githubusercontent.com/44163510/66252376-cf906180-e795-11e9-9d70-edf744e2a137.png)

- My Travel Page is a management page of the user. User can add a new travel plan, edit his/her own travel plans.
- Each travel schedule should be formed with `thumbnail`, `title`, `period`, `tags`, `description`. The thumbnail can be added from user, or we can get one of pictures of travel sites from google maps api.

![User travel Page](https://user-images.githubusercontent.com/44163510/66252382-da4af680-e795-11e9-8407-df0f0c721003.png)

- This page is user table page. A user can see other travel schedule which is set to `public` from schedule maintainer. Other stuff is same from My Travel Page.

![Reent Travel Page](https://user-images.githubusercontent.com/44163510/66252384-e2a33180-e795-11e9-8644-487e44861010.png)

- When users click the top left icon, the page will show some recent registered schedules and popular schedules.
- When users search some POI data at top search bar, some relative search list will be presented.

![Create Travel Schedule](https://user-images.githubusercontent.com/44163510/66252385-ec2c9980-e795-11e9-9f0f-205450c23043.png)

- Users can create his/her plan schedule with any content.
- User must set the title of schedule and the period of the plan.
- A day schedule will be spanned with click the triangle icon.
- User should set the time period of specific place schedule first.
- When user add a plan component, he/she would drag the bottom icon to where it will be added. Then user add some more information about the schedule. The bottom icon is kind of something to enjoy traveling, e.g. famous restaurant, transportation, hotels, natural scenery, shopping.
- The picture or description of the place could be added later at `edit schedule page`.

![Travel Schedule Detail](https://user-images.githubusercontent.com/44163510/66252386-f2227a80-e795-11e9-9505-1700a071617b.png)

- When user click the schedule component, the page is moved to schedule detail page. This page contains all information about schedule, some reactions of the schedule.
- When users click `Fork` button, this schedule is cloned to his/her own page and this could be dealt with different schedule.
- The user who owns this schedule would click `Edit` button to edit some place or description.

![Travel Settings](https://user-images.githubusercontent.com/44163510/66252390-f8185b80-e795-11e9-9cf4-680c2e74cdda.png)

- Each plan schedule has to have this schedule setting page.
- User can search collaborator of schedule. Collaborator could get some authority of the schedule. When user search the user id, the recommended user id will be listed.
- When user set the schedule to `private`, the schedule will be shown only maintainer.

## TODOlist of User Interface
1. User Setting Page
  - User can be update their thumbnail, nickname, password.
2. Fork Page
  - The fork management page might be need for forked user.

