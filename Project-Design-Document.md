# Motivation

## Problem we are solving
The primary problem we are addressing is the widespread issue of loneliness and isolation among elderly individuals and those who struggle to find companionship and assistance for their daily activities. Traditional companion services can be expensive and not always readily available. Our motivation is to create an accessible and cost-effective solution that connects those in need with companions who are willing to help, thereby improving the quality of life for our target audience.

# Requirements

## First Release Requirements
In the first release of our Companion-for-hire app, we plan to deliver the following key requirements:

1. **Authentication and Authorization:** Implement user registration, login, and profile creation for both companions and requesters.
2. **Profile Creation:** Implement profile creation for each use as both main users need a profile to effectively match them with each other.
2. **Activity-Based Matching:** Enable requesters to filter and choose companions who have applied to their posted requests, and allow companions to filter requests based on specific categories or keywords in the task's short description.
3. **User-Friendly Interface:** Create a user-friendly and intuitive interface for a seamless user experience.

## Future Scenarios
In future releases, we aim to enable the following scenarios:

1. **Enhanced Location-Based Services:** Improve location-based matching accuracy.
2. **Rating and Review System:** Integrate a system for users to rate and review companions to maintain service quality.
3. **Real-Time Messaging:** Enable real-time messaging and communication between companions and requesters.
4. **Expansion to Wider Activities:** Expand the range of activities and services offered on the platform.
5. **Integrated Background Checks:** Enhance security with integrated background checks.
6. **Payment Options Enhancement:** Add more integrated payment options or services.

# Design Choices

## WireFrames Desktop and Mobile View 
- other pages are to be designed along the project creation

![Desktop View](https://github.com/TeamFuchsia-ITDev/IT-Development-Project/blob/39626ec39c4d386b8ec7ba308763b41f5c1e9067/Wireframes/Desktop.png)

![Mobile View](https://github.com/TeamFuchsia-ITDev/IT-Development-Project/blob/39626ec39c4d386b8ec7ba308763b41f5c1e9067/Wireframes/Mobile.png)

## Current Design
The current design of the app focuses on a user-friendly and straightforward interface. It includes user authentication, activity-based matching, and a user-friendly interface. The design prioritizes ease of use for both companions and requesters, ensuring a seamless experience.

## Alternative Designs
During the design phase, we considered various alternatives, including different user interface layouts and payment models. However, we ultimately chose a design that emphasizes simplicity and accessibility for a wide range of users.

# Open Questions

## Topics Needing Clarification
- Define the essential fields and data requirements for the application.
- Determine the exact flow of user interactions within the platform.
- Identify where and how to integrate optional scenarios considering our project timeline.

## Topics Needing a Decision
- Finalize the list of required fields and data for the application, improving our development process significantly.
- Define the precise user flow to ensure a seamless user experience.
- Make decisions about integrating optional scenarios based on available time and project priorities.

# Project Risks

## Areas of Uncertainty
- Market acceptance and user adoption rates are uncertain, as the success of the app relies on users' willingness to use the platform.
- Competition from existing companion matching apps could impact our app's market penetration.

# Technical Stack

Our technical stack for the development of the Companion-for-hire app includes the following technologies:
- Frontend Framework: Next.js | Tailwind CSS
- Programming Language: Typescript
- Database: MongoDB
- ORM (Object-Relational Mapping): Prisma
- Authentication: NextAuth

---

# Project Plan - Companion-for-hire Platform

## Project Timeline: September 9, 2023, to December 9, 2023

| Feature                                           | Task                                 | Assigned to          | Estimate | Start Date | Due Date   |
|---------------------------------------------------|--------------------------------------|----------------------|----------|------------|------------|
| **Milestone 1: MVP Development**                   |                                      |                      |          |            |            |
| Authentication and Authorization                  | Requirement Analysis                 | Joseph Angelo Guerra | 5 days   | 09/10/2023 | 09/14/2023 |
| Profile Creation                                  | Database Schema Design               | Joseph Angelo Guerra | 3 days   | 09/15/2023 | 09/17/2023 |
|                                                   | Front-end Wireframing                | Michael Chua         | 4 days   | 09/18/2023 | 09/21/2023 |
| Authentication and Authorization                  | Back-end API Design                  | Joseph Angelo Guerra | 4 days   | 09/22/2023 | 09/25/2023 |
| User-Friendly Interface                           | Front-end Development (All Pages)    | Michael Chua         | 10 days  | 09/26/2023 | 10/07/2023 |
| Authentication and Authorization                  | Back-end Development (Authentication)| Joseph Angelo Guerra | 8 days   | 10/08/2023 | 10/15/2023 |
| User-Friendly Interface                           | Validations, Testing, Bug Fixing     | Both                 | 5 days   | 10/16/2023 | 10/20/2023 |
| **Milestone 2: MVP Deployment**                   |                                      |                      |          |            |            |
| Activity-Based Matching                           | Backend API for CRUD functionality   | Joseph Angelo Guerra | 7 days   | 10/21/2023 | 10/27/2023 |
| Activity-Based Matching                           | Frontend, Data Fetching and Logic    | Michael Chua         | 3 days   | 10/28/2023 | 10/30/2023 |
| User-Friendly Interface                           | Bug Fixing and Improvements          | Both                 | 5 days   | 10/31/2023 | 11/04/2023 |
| **Milestone 3: Optional Features**               |                                      |                      |          |            |            |
| Enhanced Location-Based Services                  | Enhanced Location-Based Services     | Joseph Angelo Guerra | 7 days  | 11/05/2023 | 11/12/2023 |
| Rating and Review System                         | Integration of Rating System         | Both                 | 6 days   | 11/13/2023 | 11/18/2023 |
| Integrated Background Checks                     | Background Check Implementation      | Joseph Angelo Guerra | 7 days   | 11/19/2023 | 11/26/2023 |
| **Final Testing and Documentation**               |                                      |                      |          |            |            |
| User-Friendly Interface                           | Final Testing and Bug Fixing         | Both                 | 4 days   | 11/27/2023 | 12/01/2023 |
|                                                   | Project Deployment and Testing       | Both                 | 2 days   | 12/02/2023 | 12/03/2023 |
|                                                   | Documentation and Report Writing     | Both                 | 2 days   | 12/04/2023 | 12/05/2023 |
| **Project Presentation**                         |                                      |                      |          |            |            |
|                                                   | Presentation and Submission          | Both                 | 4 days    | 12/06/2023 | 12/09/2023 |

**Total Project Duration:** 91 days

**Assigned Roles:**
- Joseph Angelo Guerra: Back-end Development, Database Design, Integration of Optional Features.
- Michael Chua: Front-end Development, UI/UX Design.

## Resources Needed
- Proficiency in Next.js, Typescript, MongoDB, Prisma, and NextAuth.

## Duration
The development timeline for the first release, ending with the project presentation, is estimated to be approximately three months, aligning with our class end date on December 9, 2023. This includes design, development, testing, and deployment phases. Future releases will depend on user feedback and market conditions, with optional features like enhanced location services (potentially using Mapbox) considered for implementation based on project progress and priorities.

