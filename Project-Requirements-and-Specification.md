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

# User Interface Requirements
content