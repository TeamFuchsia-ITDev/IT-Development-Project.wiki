# Motivation

## Problem we are solving
The primary problem we are addressing is the widespread issue of loneliness and isolation among elderly individuals and those who struggle to find companionship and assistance for their daily activities. Traditional companion services can be expensive and not always readily available. Our motivation is to create an accessible and cost-effective solution that connects those in need with companions who are willing to help, thereby improving the quality of life for our target audience.

# Requirements

## First Release Requirements
In the first release of our Companion-for-hire app, we plan to deliver the following key requirements:

1. **Authentication and Authorization:** Implement user registration, login, and profile creation for both companions and requesters.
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

## Current Design
The current design of the app focuses on a user-friendly and straightforward interface. It includes user authentication, activity-based matching, and a user-friendly interface. The design prioritizes ease of use for both companions and requesters, ensuring a seamless experience.

## Alternative Designs
During the design phase, we considered various alternatives, including different user interface layouts and payment models. However, we ultimately chose a design that emphasizes simplicity and accessibility for a wide range of users.

# Open Questions

## Topics Needing Clarification
- The pricing model for companion services.
- The specific criteria for background checks and user safety.
- The exact methods for verifying user identities.

## Topics Needing a Decision
- The choice of messaging and communication tools within the app.
- The strategy for marketing and user acquisition.
- The approach to addressing user feedback and concerns.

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

## Project Plan - Companion-for-hire Platform

### Project Timeline: September 9, 2023, to December 9, 2023

| Task                                 | Assigned to          | Estimate | Due Date   |
|--------------------------------------|----------------------|----------|------------|
| **Milestone 1: MVP Development**     |                      |          |            |
| Requirement Analysis                 | Joseph Angelo Guerra | 5 days   | 09/15/2023 |
| Database Schema Design               | Joseph Angelo Guerra | 3 days   | 09/18/2023 |
| Front-end Wireframing                | Michael Chua         | 4 days   | 09/19/2023 |
| Back-end API Design                  | Joseph Angelo Guerra | 4 days   | 09/22/2023 |
| Front-end Development (Login, Signup)| Michael Chua         | 10 days  | 09/30/2023 |
| Back-end Development (Authentication)| Joseph Angelo Guerra | 8 days   | 10/05/2023 |
| MVP Testing and Bug Fixing           | Both                 | 5 days   | 10/10/2023 |
| **Milestone 2: MVP Deployment**      |                      |          |            |
| Deployment to Hosting Environment    | Joseph Angelo Guerra | 3 days   | 10/13/2023 |
| User Testing and Feedback Collection | Both                 | 7 days   | 10/20/2023 |
| Bug Fixing and Improvements          | Both                 | 7 days   | 10/27/2023 |
| **Milestone 3: Additional Features** |                      |          |            |
| Front-end Design for Future Scenarios| Michael Chua         | 10 days  | 11/10/2023 |
| Back-end Development (Messaging)     | Joseph Angelo Guerra | 12 days  | 11/22/2023 |
| Integration of Rating System         | Both                 | 8 days   | 11/30/2023 |
| Enhanced Location Services           | Joseph Angelo Guerra | 10 days  | 12/10/2023 |
| **Final Testing and Documentation**  |                      |          |            |
| Final Testing and Bug Fixing         | Both                 | 10 days  | 12/20/2023 |
| Documentation and Report Writing     | Both                 | 10 days  | 12/30/2023 |
| **Project Completion**               |                      |          |            |
| Presentation and Submission          | Both                 | 3 days   | 01/03/2024 |

*Note: Tasks in the "Additional Features" milestone can be adjusted based on project progress and priorities.*

### Assigned Roles:
- Joseph Angelo Guerra: Back-end Development, Database Design, Integration of Additional Features.
- Michael Chua: Front-end Development, UI/UX Design, Front-end Design for Future Scenarios.

This plan outlines the tasks and assignments for the development of the Companion-for-hire platform, considering the project's timeframe and the division of work between front-end and back-end tasks. Please adjust the tasks and timelines as needed based on your project's specific requirements and progress.

## Sources Needed
- Development resources, including software engineers proficient in Next.js, Typescript, MongoDB, Prisma, and NextAuth.

## Duration
The development timeline for the first release is estimated to be approximately three months. This includes design, development, testing, and deployment phases. Future releases will depend on user feedback and market conditions.
