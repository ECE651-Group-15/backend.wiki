## Sprint 1 / Milestone 1:
### Meeting 1
#### Jan 14:
- Agenda: Discuss project ideas and finalize our project scope
- Notes: 
  - We explored some options of the project. Everyone needed to come up with 5 ideas. Since many students proposed ideas related to social media and item selling, the team then formed a consensus to build an online exchange platform, Uwaterloo Exchange.
  - The team asked each member to think about what area of the project they want to work on, (frontend/backend) Teammates are encouraged to work on an area based on interest and preferences. 
  - Teammates are encouraged to express their ideas/questions via online chat. They are also encouraged to raise concerns before and during meetings. 

***

### Meeting 2
#### Jan 16
- Agenda: Setup github repository and divide tasks into each group members
- Notes:
  - Our project is a mobile app that requires both frontend user interaction and backend services, and we have six members in our group, so we decided that three people work
  - Front-end(FE) and Back-end(BE) 
  - on the backend APIs and three people work on mobile UI implementation
  - Yu Xia, Leo Zhang, Ziniu Yu - FE  | Hualong Qia Guangwei Tang Yue Wang BE
  - We finalized on the framework / technology used for FE and BE, also setup the github repo and committed the basic code skeleton
  - Teammates are encouraged to think what tasks are needed

***

### Meeting 3
#### Jan 21
- Agenda: Weekly updates about project progress
- Notes:
  - We setup the kanban board on github and divide our user requirements into small user stories and trackable issues
  - Came up with three milestones:
    - The first milestone is to implement post-related API services, such as create post, show post lists, update post and delete post, also part of profile related service.
    - The second milestone is to implement the rest of the profile service, user authentication and user authorization, and start on chatting features. 
    - The third milestone is to finish implementing the real-time chat functionality
  - Split the features into user stories and point to some of the user stories. We used planning poker method to come up with estimates of tickets. 

***

### Meeting 4
#### Jan 23
- Agenda: Weekly updates about project progress
- Notes:
  - A draft version of how FE looks like (a demo) was shown during the meeting, so that BE people know what to expect.
  - FE team demonstrated what the front page, chatting page and setting page looks like to BE team
  - BE service finalized on following domain driven design with quarkus:
    - BE service is using onion architecture. 
    - SQL selection was postgresql, and panache was used for interaction with sql in the backend. 
    - By using panache it’s simpler and clearer for BE to see what operation was done by each method. 
    - Lombok was also used so that we don’t need to write excessive code. (getters, setters, constructors)

***

### Meeting 5
#### Jan 28
- Agenda: Weekly updates about project progress and frontend & backend collaboration 
- Notes:
  - Code the basic UI layout on some of the frontend pages: create post page, chat page , user profile page , login page, signup page.
  - BE finished coding a listing related service and used a stub database that stores data locally. 
  - At the current stage, FE is not able to access the data.
  - Planning poker session, prioritized some BE tasks and FE tasks, pointed the tickets along the way.
***
### Meeting 6
#### Jan 30
- Agenda: Weekly updates about project progress and frontend & backend collaboration
- Notes: 
  - Code the basic UI layout on some of the frontend pages: user liked pages
  - Front-End (FE) was showing the UI during the meeting to the team and asked BE to have certain endpoints ready. Usage of the endpoints was explained during the meeting.
  - We then finalized on how the endpoint is going to behave in BE’s point of view.
***
### Meeting 7
#### Feb. 4
- Agenda: Weekly updates about project progress and frontend & backend collaboration
- Notes:
  - Provide a detailed summary of the team's recent accomplishments and any milestones reached. Specify any completed tasks or significant advancements made since the last meeting.
  - Front-End (FE) Developments: Highlight specific updates related to the front-end work. Mention any new features implemented, bug fixes, or UI/UX improvements that have been made. Discuss how these changes contribute to the project's goals.

- Team Discussions: Summarize the key points of discussion among the team members. This could include challenges faced, solutions proposed, or strategic decisions made to address certain issues. Emphasize any consensus reached or action items identified to move forward.
***
### Meeting 8
#### Feb. 6
- Agenda：Weekly updates about project progress
- Notes: 
  - BE finished create-listing post, get listing post, update listing, and delete listing endpoint and started working on profile related endpoints. (create customer profile)
***
### Meeting 9
#### Feb. 11
- Agenda: Weekly updates about project progress and frontend & backend collaboration
- Notes:
  - Deploy the local codebase to AWS and appropriately setup the firewall so that end user can call the service APIs
  - BE finished create-profile, get profile, update profile, and delete profile endpoint.
  - Communicate user input requirements with the team members responsible for the backend and complete the backend api.
  - FE has completed the development of the user registration function and combined the front interface and the backend API.
***
### Meeting 10 
#### Feb 13
- Agenda: Synchronized the design process and assigned unit tests and integration tests to group members.
- Notes:
  - Current design processes have been synchronized and the kanban board gets updated in which removing old issues and assigning new Todo tasks.
  - Labels and priority has been re-considered and assigned for each issue, including rearranging the tickets and keeping it on track with the current work.
  - Since BE changed the logic of how listing and profile works. For example: without a valid customer profile Id, a listing cannot be created. Without a valid customer profile Id, a listing cannot be updated etc. 
***
### Meeting 11
#### Feb 18
- Agenda: Weekly updates about project process and prepare for midterm review
- Notes:
  - Continue the ongoing process in unit testing, ensuring individual modules of the software are functioning correctly.
  - Prepare the initial dataset for the database, making sure the database is pre-loaded with necessary data for testing
  - Create the midterm review presentation and a comprehensive script for it 
  - Find a bug case that when a new user registered and lookup he/she created post list, the API returned error
***
### Meeting 12
#### Feb 20
- Agenda: Brief update from BE and FE
- Notes:
  - BE kept on adding tests and fixing some newly discovered bugs
  - `BE` added `unstar-lising` endpoint along with tests for `FE`
***
### Meeting 13
#### Feb 25
- Agenda: Brief update from BE and FE
- Notes:
  -FE add login and logout page
***
### Meeting 14
#### March 05
- Agenda: frontend talked about progress with editing profile page, will work on uploading photo
***
### Meeting 15
#### March 10
- Agenda: Brief update on the current progress.
- Notes: Added title search and email check functionality in backend. Unit tests and IT are applied to the new function. Decide the tasks and date for next milestone.
***
### Meeting 16
#### March 12
- Agenda: Brief update on the current progress and make plans for the next sprint
- Notes: Start the implementation for authentication function. Decide the date for the next sprint.
***
### Meeting 17
#### March 17
- Agenda: Brief update on the current progress and make plans for the next sprint
- Notes: add search function and star button in front. add integration test in login and logout function.fixed some bugs in front.Decide the tasks and date for next milestone.
***
### Meeting 18
#### March 24
- Agenda: Collaborate on the current progress.Set deadlines for the current work on hand before final presentation.
- Notes: Add chat feature in the front end. Add an authentication feature in the back end. Assign people to complete all test cases in the back end.
