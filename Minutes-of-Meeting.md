# Meeting Minutes

- [September 14, 2023](#september-14-2023)
- [September 21, 2023](#september-21-2023)
- [September 28, 2023](#september-28-2023)
- [October 12, 2023](#october-12-2023)
- [October 19, 2023](#october-19-2023)
- [October 26, 2023](#october-26-2023)
- [November 2, 2023](#November-2-2023)

---

## September 14, 2023

**Location:** VCC Library  
**Attendees:**
- Joseph Angelo Guerra
- Michael Chua

### Agenda:
1. Discussion on Pages
2. MVP Flow Discussion
3. Additional Points

### Minutes:

#### 1. Discussion on Pages:
- Discussed the pages to be created for the project.
- Pages under the "Create" category:
  - Profile Page
  - Request Page
  - Rating
- Pages under the "Read" category:
  - Profile page
  - Request Page
  - Jobs Page
  - User Request Dashboard
  - User Jobs Dashboard
- Pages under the "Update" category:
  - Profile
  - Request
  - Jobs
- Mentioned additional pages like Landing page, Credentials Login Page, Credentials Register Page, Auth Dashboard, and User Dashboard.

#### 2. MVP Flow Discussion:
- Outlined the flow of the MVP (Minimum Viable Product).
- Described the "Happy Path" as follows:
  - Create Request
  - View (Search or Filter requests)
  - Contact requester
  - Complete Application
  - Contact companion
  - Application accepted
  - Task done
  - Rating
- Mentioned the "Delete" scenario:
  - View
  - Pending application
  - Gone

#### 3. Additional Points:
- Opened the floor for additional points to be discussed.
- [Any additional points discussed during the meeting can be added here. For example:]
  - Discussed the timeline for completing the MVP.
  - Talked about potential challenges in the development process.

### Action Items:
- [List any specific action items and assign responsible parties. For example:]
  - Michael Chua to create wireframes for landing page till next meeting.
  - Joseph Angelo Guerra to research more about CRUD implementation for NextJS by next meeting.

### Next Meeting:
- The next meeting is scheduled for September 21, 2023 at 3:00 PM.

### Adjournment:
- The meeting was adjourned at 5:00 PM.

---

## September 21, 2023

**Location:** VCC Library  
**Attendees:**  
- Joseph Angelo Guerra
- Michael Chua

### Agenda:
1. Design Discussion
2. Task Assignment
3. Additional Points

### Minutes:

#### 1. Design Discussion:
- Discussed the designs required for our project.
- **Completed Designs:**
  - Login page
  - Signup page
  - Profile creation page
  - Landing page
  - Post request page
  - My requests page
  - My jobs page
- *Note: These designs are for both mobile and desktop. We'll decide on other page designs later.*

#### 2. Task Assignment:
- Outlined the features to be added and discussed who will work on each feature.
- Michael Chua will lead the design work on Figma and initiate coding for the initial pages with Joseph Angelo Guerra providing regular input.
- **Progress on backend:**
  - Authentication and authorization are nearly complete.
  - Remaining tasks include finalizing validations and ensuring data is correctly passed to sessions.

#### 3. Additional Points:
- Discussed the order of development (Mobile or Desktop first).
- Explored additional features to be added over time.

### Action Items:
- Michael Chua:
  - Start coding the landing page and conduct further research on SASS.
  - **What's Next:** Continue design and coding tasks, collaborate closely with Joseph Angelo Guerra for input.

- Joseph Angelo Guerra:
  - Research Next.js 13 router handlers.
  - Implement the redirection of new users to the profile creation page if necessary.
  - **What's Next:** Complete the router handlers research and work on CRUD APIs for the main application.

### Summary:
- **Michael Chua:** Started coding the landing page, focused on SASS research, and will continue design and coding tasks with input from Joseph Angelo Guerra.
- **Joseph Angelo Guerra:** Researching Next.js 13 router handlers, working on user redirection logic, and next steps involve completing router handlers research and developing CRUD APIs for the application.

### Next Meeting:
- Scheduled for September 28, 2023, at 4:00 PM.

### Adjournment:
- The meeting adjourned at 5:05 PM.

---

## September 28, 2023

**Location:** Discord

**Attendees:**  
- Joseph Angelo Guerra
- Michael Chua

### Agenda:
1. Updates
2. Next Steps
3. Blockers

### Minutes:

#### 1. Updates:
- **Joseph Angelo Guerra's Updates:**
  - Enhanced authentication and authorization mechanisms for the project.
  - Updated the schema to accommodate changes in the address field for the profile, adapting it to Mapbox.
  - Fixed bugs and added error checks and guards for a better user experience.
  - Implemented loading for profile creation to provide feedback to users.
  - Added the ability to select and save a profile picture using Cloudinary, limiting one image per user.
  - Successfully integrated the Post Request API into the project.
  - Improved the overall functionality of post request features.
  - Started work on implementing search and filter capabilities.
  - Discussed and planned the approach for handling search functionality.

- **Michael Chua's Updates:**
  - Fixed and designed some pages.
  - started Coding Log in and Sign up page
  - Fixed bugs and discussed further flow of the website.
  - Finalize fields for post request
  - started coding register profile 
  - finish card design for post request Card

#### 2. Next Steps:
- **Joseph Angelo Guerra's Next Steps:**
  - Work on Edit Profile code 
  - Continue working on implementing search and filter capabilities.
  - Work on the API routes
- **Michael Chua's Next Steps:**
  - if done with sign up , sign in and create profile start coding dashboard and other pages
  - work on logic for the Requester and Companion Button 
- **Both:**
- Further discussions and finalization of the approach for handling search functionality.

#### 3. Blockers:
- **Joseph Angelo Guerra's Blockers:**
  - Blocker 1: Determining the best approach for implementing search considering multiple options, while prioritizing the user's perspective.
  - Blocker 2: Upcoming family events that may limit study and coding time.

- **Michael Chua's Blockers:**
  - None at the moment 

### Summary:
- Joseph Angelo Guerra provided updates on authentication, authorization, profile creation, Post Request API, and the start of search and filter capabilities.
- The team will continue working on planned tasks and address blockers as needed.

### Next Meeting:
- Scheduled for October 5, 2023, between 1:00 PM to 5:00 PM.

### Adjournment:
- The meeting adjourned at 11:30 pm.

---

## October 12, 2023

**Location:** Discord

**Attendees:**  
- Joseph Angelo Guerra
- Michael Chua

## Agenda
1. Updates
2. Next Steps
3. Blockers

## Minutes

### 1. Updates

#### Joseph Angelo Guerra's Updates
  - Fixed error handling for register, login, and profile creation.
  - Fixed displaying of success, error, and loading toasts for login, register, and profile creation.
  - Fixed Card, Request Card, Homepage.
  - Added POST and GET for user requests.
  - Updated schema, organized code a little bit better to avoid a lot of clutter.
  - Added data fetching for request.
  - Added a lot of logic for showing and hiding forms such as applications form and some card options.
  - Added Search and Filter functionality.
  - Added application to request functionality.
  - Added API for post application.
  - Added dynamic drop-down for City category on the homepage.
  - Added map template.

#### Michael Chua's Updates
  - Fixed the initial design for cards and homepage
  - Added API for delete request created by the user
  - fetch data for the request cards 
  - Added pop up for application form 
  - Work on navbar design and help determining path of the user by underline design
  - added profile pop up for signing out 
  - fixed some issues regarding stretch images on profile and on cards
### 2. Next Steps

#### Joseph Angelo Guerra's Next Steps
- Work on complete edit request page
- Create edit request API
- work on the rest of my request page filtering for all request status

#### Michael Chua's Next Steps
- Think of design for the profile page 
- help implement edit request API
- Start coding the Landing page of the WebApp

### 3. Blockers

#### Joseph Angelo Guerra's Blockers
- Nothing major this week

#### Michael Chua's Blockers
- Nothing major me and my partner have been doing well

## Summary

In the meeting held on October 12, 2023, Joseph Angelo Guerra reported significant progress in the project:

- He addressed error handling for register, login, and profile creation, ensuring a smoother user experience.
- Joseph improved the presentation of success, error, and loading messages in login, registration, and profile creation.
- Work on the Card, Request Card, and Homepage sections resulted in enhancements to these features.
- Added POST and GET functionalities for user requests, improving data interactions.
- He organized the project's schema for better code management, reducing clutter.
- Implemented data fetching for requests and introduced logic for displaying and hiding various forms and card options.
- Added search and filter capabilities, enriching the user experience.
- The application to request functionality and the addition of an API for post applications were notable achievements.
- Joseph also introduced a dynamic map template that displays routes dynamically based on startLocation and endLocation, along with directions for navigation.

On the other hand, Michael Chua's updates are.

- He made the interface for all the pages 
- improved cards seen by either requester and companion
- helped on implementing delete request API and fetching data to the request card
- used usePathname for navbar for the user to make them determine which page they are on
- Finished setting up the post request page and form.
- implemented a pop up for the apply form.

There are no major blockers for Joseph Angelo Guerra this week. also, Michael Chua's blockers are none this week also.

The team is committed to ongoing work on their respective tasks and addressing any issues that may arise. The next meeting is scheduled for October 19, 2023, between 1:00 PM to 11:00 PM.

- The team will continue working on planned tasks and address blockers as needed.

## Next Meeting

Scheduled for October 19, 2023, between 1:00 PM to 11:00 PM.

## Adjournment
The meeting adjourned at 11:30 pm.

---

## October 19, 2023

**Location:** Discord

**Attendees:**  
- Joseph Angelo Guerra
- Michael Chua

## Agenda
1. Updates
2. Next Steps
3. Blockers

## Minutes

### 1. Updates

#### Joseph Angelo Guerra's Updates
##### FrontEnd: 
  - Enhanced Input Validation: Adjusted the input field for creating a specific request to accept only positive floating-point numbers.
  - Request Card Features: Implemented features to display the number of applications for a request and indicate if there are no applications for a 
    particular request.
  - Dynamic Age Calculator: Added a dynamic age calculator based on the age of a companion or requester.
  - Companion Card Improvements: Enhanced the companion card to accept application properties.
  - Dynamic Display: Implemented dynamic display of companion cards based on user requests.
  - Request Details: Added the ability to display request details on the applicants' page for an improved user experience.
  - Create Request Page: Improved data handling for the number of companions needed for a request.

##### BackEnd: 
  - Enabled the use of the backend API to accept companion applications.
  - Updated request card options based on the request's status.
  - Added the ability to view currently accepted applicants for a request.
  - Implemented the ability to see the number of companions needed and the requester/companion mode on the dashboard.
  - Created an applications API that filters applications by requestID, designed for displaying applications for specific requests.
  - Modified the Post applications API to allow only one application per user for a specific request and to block invalid input amounts.
  - Edited the application model schema to include compCity and compImage.
  - Updated the Post applications API to include compCity and compImage during application creation.
  - Created a dynamic request route using the [id] API.
  - Developed an interface for CompanionCard.
  - Updated the RequestProps interface.
  - Created a Patch Applications API to enable the acceptance of companion applications and dynamic updates of the request status when conditions are 
    met.
  - Updated the behavior of canceling requests; data is no longer deleted for historical reference.
  - Enhanced the Accept Application API logic to update the status of other applicants who weren't chosen for the request.


#### Michael Chua's Updates

  - Created necessary forms for both comapnion and requester
  - adjusted some issues regarding cards 
  - enhance the dashboard page of the user both companion and requester
  - fixed some issues regarding some buttons 
  - Updated necessary props i have encountered (for example ApplicationCardFormProps)
  - Displayed number of the companion needed on the card to each request 
  - Added the ability to view currently accepted applicants for a request
  - Companion Card Improvements: Enhanced the companion card to accept application properties
  - Request Card Improvements: Enhance and adjusted some UI to make it more understandable.


### 2. Next Steps

#### Joseph Angelo Guerra's Next Steps
- Finish websocket functionality to properly update current user location
- Work on companion data to be displayed
- Work on how rating and review will be implemented

#### Michael Chua's Next Steps
- debug and find issues regarding user experience and user flow
- start working on dashboard page to make it more cleaner 
- start creating profile page

### 3. Blockers

#### Joseph Angelo Guerra's Blockers
- Trying to figure out how to properly use web socket for map and chat functionality
#### Michael Chua's Blockers
- to be filled up

## Summary

### Joseph Angelo Guerra's Updates
#### FrontEnd:

- Improved input validation.
- Enhanced request card features.
- Added dynamic age calculator.
- Streamlined companion card functionality.
- Improved user request display.
- Enhanced request details.

#### BackEnd:

- Enabled companion application handling.
- Streamlined request card options.
- Added applicant visibility.
- Implemented dynamic companion count.
- Enhanced application filtering.
- Improved request data management.
- Enhanced API and data handling.
- Streamlined request cancellation.
- Improved application acceptance logic.


### Michael Chua's Updates

#### FrontEnd:

- Added Profile Page
- Added Applicants page dropdowns 
- added loading for profile page info
- added application edit form 
- made adjustments for cards


#### BackEnd:

- added props and interfaces for certain items


**Next Meeting:** Scheduled for October 26, 2023, between 1:00 PM to 11:00 PM.


## Next Meeting

Scheduled for October 26, 2023, between 1:00 PM to 11:00 PM.

## Adjournment
The meeting adjourned at 11:30 pm.

---

## October 26, 2023

**Location:** Discord

**Attendees:**  
- Joseph Angelo Guerra
- Michael Chua

## Agenda
1. Updates
2. Next Steps
3. Blockers

## Minutes

### 1. Updates

#### Joseph Angelo Guerra's Updates
##### FrontEnd:
- Enhanced search functionality to adapt to the active tab, providing a more intuitive user experience.
- Streamlined the code for the dashboard page, improving code maintainability and readability.
- Implemented a mode provider context for maintaining the user's mode selection across different pages and tabs, ensuring a consistent experience.
- Resolved issues with the navbar mode toggle, ensuring it functions as expected.
- Modularized the application form within the dashboard page, enhancing code organization and cleanliness.
- Added a feature that allows users to view profile pictures by clicking on them in user cards.
  
##### BackEnd: 
- Established an applications API for retrieving all applications, improving data access capabilities.


#### Michael Chua's Updates

- Fixed some of the code for the dashboard page, improving code maintainability and readability.
- Implemented a mode provider context for maintaining the user's mode selection across different pages and tabs, ensuring a consistent experience.
- resolved some issues regarding card infos do display them properly
- fixed profile page info card to make it more not cluttered
- fixed application edit form


### 2. Next Steps

#### Joseph Angelo Guerra's Next Steps
- Finish the other tabs for the companion
- Check the whole project again from start to finish, add necessary validations.

#### Michael Chua's Next Steps
- make UI cleaner 
- check for bugs and issues regarding all buttons (if there are any buttons the users can spam)

### 3. Blockers

#### Joseph Angelo Guerra's Blockers
- Encountered hydration error which is caused by the top level mode provider context
#### Michael Chua's Blockers
-  Encountered hydration error which me and my team worked on that took us almost 1 day 

## Summary

### Joseph Angelo Guerra's Updates
- Basically for this week's update, it's a lot of frontend functionality and bug fixing


### Michael Chua's Updates
- What i have done this week is quite few, just few front ends and back ends.

**Next Meeting:** Scheduled for October 26, 2023, between 1:00 PM to 11:00 PM.


## Next Meeting

Scheduled for November 2, 2023, between 1:00 PM to 11:00 PM.

## Adjournment
The meeting adjourned at 11:30 pm.



--- 

## November 2, 2023

**Location:** Discord

**Attendees:**  
- Joseph Angelo Guerra
- Michael Chua

## Agenda
1. Updates
2. Next Steps
3. Blockers

## Minutes

### 1. Updates

#### Joseph Angelo Guerra's Updates
##### FrontEnd: 
- Fixed Edit profile button to only appear when the profile being viewed is for the current user in session.
- Fixed login toast message displaying multiple times and even after logout.
- Redirected to dashboard instead of profile now upon log in.
- Added view profile functionality for accepted applicants
- Added status display on pending applications card, so that user can see if that application has been accepted or not.
- Fixed bugs with Cancelling a pending or accepted application
- Fixed bugs with login redirection, specifically the part wherein upon login the user still sees the login page.
- Fixed bug regarding signout, the user still sees the dashboard page, the proper behaviour should be upon logout the user will be redirected back to 
  login page or landing page.
- Added Edit Request functionality
- Edited Request Card to cater and adjust to edit request functionality
- Edited dashboard to cater to edit request functionality

##### Backend:
- Added lapse checker function to check  whether requests with created date time is less than current date it will automatically be marked as "Lapsed"
- Added edit request API

#### Michael Chua's Updates

- To be Filled Up


### 2. Next Steps

#### Joseph Angelo Guerra's Next Steps
- Finish map and chat functionality

#### Michael Chua's Next Steps
- To be Filled Up

### 3. Blockers

#### Joseph Angelo Guerra's Blockers
- Having a hard time making the map and chat work together, they are both using websocket for their functionality
#### Michael Chua's Blockers
-  

## Summary

### Joseph Angelo Guerra's Updates
- Basically, there were many updates, please just refer back to the updates shared. However, what I want to most point out is all the hardwork involved in making the web socket work and also the deployment. 


### Michael Chua's Updates
- 

**Next Meeting:** Scheduled for November 9, 2023, between 1:00 PM to 11:00 PM.


## Next Meeting

Scheduled for November 9, 2023, between 1:00 PM to 11:00 PM.

## Adjournment
The meeting adjourned at 11:30 pm.
