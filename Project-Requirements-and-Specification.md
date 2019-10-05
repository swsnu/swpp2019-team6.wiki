# Tripplannet
_Requirments and Specification Document_

# Revision History
* Rev. 1.0 2019-10-06 - initial version

# Project Abstract

**Triplannet** is a service that helps users to organize, search, and share plans for a trip. Our service provides a simple drag and drop UI when users build plans, and this can reduce users’ inconvenience greatly. Users don’t have to tackle with typing schedules using their small mobile devices, instead they can work with PC and edit small details with their phone. Of course, our consistent, simple UI for any devices will make it quick and convenient for users to build and read trip plans anytime, anywhere. In addition to providing such a power planner, users can share and edit plans with fellow travelers. Users can add their friends as collaborators, discuss and build their plan together. They can even share trip plans with people over the world, as **Triplannet** provides a community for travel lovers where they can share their successful trip plans. Users don’t have to make a trip plan from scratch. Instead, they may find a popular plan for a specific region or mood in our community, copy it and edit the plan to match his or her own taste. Our recommendation algorithm helps users to find plans that match users’ keyword. Users can also use our service like a blog posting, as **Triplannet** allows users to attach descriptions and photos to their plan.  
You don’t have to use multiple apps or different environments to arrange all the things regarding a single trip. **JUST USE Triplannet!**

# Customer
content

# Competitive Landscape
In General, people who wants to make a readable trip plan alone or together, and keep own travel diary while traveling will use this site.

Specifically, we expect people who already have plan roughly, who wants to make a readable trip plan with a simple block design. Also who wants to share and edit trip plan easily with fellow travelers can use this site. People who don’t have rough plan can also make a plan by searching, and forking other people’s plan. 


# User Stories
### Feature 1. Logging in (Example)
* Scenario: A user wants to log in to Triplannet website, as Triplannet service requires all users to login.
* Acceptance Test:
  - Given: The user is not logged in and is on the _login page(1)_.
  - When: The user fills in email and password and presses submit button
  - Then: Login succeeds, and the user is redirected to the _explore page(2)_.
* Exceptions
  - If the user gives wrong email or password, login fails and the user stays on the _login page_.
  - If the user tries to access service pages that needs login typing url manually, the user is redirected to _login page_.

### Feature 5. Searching for plan
* Feature: Search for the plan 
* Scenario: A user wants to search for the other people’s plan
* Acceptance Test
  - Given: Logined user on some page (all pages have search tab)
  - When: User put the search keyword on the search tab, and click the search icon
  - Then: User move to ‘Travel Search Page’ with list of preview of other people’s travel plan or post, which is sorted by correlation with keyword, recentness and popularity
* Acceptance Test
  - Given: Logined user on some page (all pages have search tab)
  - When: User put the search keyword
  - Then: User can see a search preview just below the search tab
  - When: User click ‘tag of the plan’ among the list of preview
  - Then: User move to ‘Travel Search Page’ with list of preview of other people’s travel plan or post, which is sorted by correlation with keyword, recentness and popularity

* Exception: When user click search icon without putting keyword on search tab, user will see a plans with a highest popularity.

### Feature 6. Searching for a User
* Feature: Search for the user
* Scenario: A user wants to search for other user who have interesting travel plans
* Acceptance Test
  - Given: Logined user on some page (all pages have search tab)
  - When: User put the search keyword
  - Then: User can see a search preview just below the search tab
  - When: User click other user among the list of preview
  - Then: User move to ‘User Travel Page’ of choosed user, with list of plan previews
* Exception: When the search keyword is not appropriate, there can be no user on the list of preview, just places.

### Feature 7. Watching other people’s plan
* Feature: Watch other people’s travel schedule detail.
* Scenario: A user wants to watch other people’s plan with detail
* Acceptance Test
  - Given: User is on ‘Travel Search Page’ or ‘User Travel Page’
  - When: User click the preview of plan among the list
  - Then: User move to ‘Travel Schedule Detail Page’ of correspond plan.
* Excpetion: 

### Feature 8. Fork other people’s plan
* Feature: Fork other people’s plan to my travel page
* Scenario: User want to store, and edit other people’s plan
* Acceptance Test
  - Given: User is on the ‘Travel Schedule Detail Page’ of other people’s plan
  - When: User click the ‘Fork’ button
  - Then: Corresponding plan will forked, so that user can watch it on ‘My Travel Page’. There would be no page move for the fork.
* Exception: It can be the plan, which is already forked by the user. 



# User Interface Requirements
content