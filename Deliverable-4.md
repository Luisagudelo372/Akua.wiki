# 1. Project Requirements
| Requirement identifier | Requirement Description | Developed (Yes / No) | Sprint |
|-------------------------|--------------------------|----------------------|---------|
| **FN01** | If the user is not registered, THEN the system must allow new users to register. | Yes | 1 |
| **FN02** | If the user attempts to register, THEN the system must require certain minimum criteria for registration. If these requirements are not met, the user will not be able to register. | Yes | 1 |
| **FN03** | If the user enters incorrect credentials during login, THEN the system should display an authentication error message. | Yes | 1 |
| **FN04** | If the user is logged in, THEN the system must allow the user to save custom routes. | Yes | 4 |
| **FN05** | If the user is logged in, THEN the system should display sites of interest depending on the user's preferences. | Yes | 3 |
| **FN06** | If the user is logged in, THEN the system should allow the user to rate the sites they have visited. | Yes | 4 |
| **FN07** | If the user is logged in, THEN the system must allow them to log out at any time. | Yes | 2 |
| **FN08** | If the user is logged in, THEN the system should provide an AI tool that allows the user to plan their travel route using AI. The AI should provide information on routes, accommodation, and tourist attractions. | Yes | 3 |
| **FN09** | If the user performs a search, the system should filter sites by location, estimated price, type of activity, and ratings from other users. | Yes | 2 |
| **FN10** | If the user is logged in, THEN the system must allow travel routes to be modified at any time. | No |  |
| **FN11** | If the user consults a site of interest, the system should display reviews and ratings from other users. | Yes | 4 |
| **FN12** | If the user is logged in, THEN the system should use AI to show an estimate of the total cost of visiting each place. | Yes | 3 |
| **FN13** | If the user is logged in, THEN the system should allow them to save a list of places they have already visited. | Yes | 4 |
| **FN14** | If the user is logged in, THEN the system should save their profile information. | Yes | 3 |
| **FN15** | If the user is logged in, THEN the system should allow other users to view their profile. | Yes | 4 |
| **FN16** | While the user is viewing a specific location, the system could display the most recent ratings for that location. | Yes | 3 |
| **FN17** | If the user is logged in, THEN the system should allow users to select their preferences in terms of price range and places of interest. | Yes | 2 |
| **FN18** | If the user is logged in, THEN the system should allow the user to modify or delete their ratings for sites or activities. | Yes | 3 |
| **FN19** | If the user is logged in, THEN the system could allow the user to modify the ratings and information of tourist sites in real time. | Yes | 3 |
| **FN20** | If the user is logged in, THEN the system must allow the user to modify their profile data and search preferences. | Yes | 3 |
| **US01** | The website should display interactive maps that clearly show the location of each point of interest, restaurant, and recommended activity. | Yes | 2 |
| **US02** | The web application should handle errors by providing clear and useful error messages. | Yes | 4 |
| **US03** | The web application must be consistent in all its typography, using the same font family and size hierarchy. | Yes | 4 |
| **US04** | The web application must be responsive to different device sizes without affecting the interactive and complete display of information. | Yes | 4 |
| **US05** | The website should include essential information that is visible at a glance: estimated price, time required, average rating, and distance from the user's current location. | Yes | 4 |
| **DB01** | All user profiles in the database must have a unique username to ensure data integrity and avoid duplicate accounts. | Yes | 3 |
| **DB02** | The user entity must be related to the routes entity in a 1-to-many relationship, since a user can have up to 10 routes at a time. | No |  |
| **DB03** | Users will be able to access their saved routes, as they can consult them at any time. | Yes | 4 |
| **DB04** | Passwords stored in the database must be encrypted using encryption algorithms to protect confidential user information. | Yes | 4 |
| **DB05** | The database must be backed up every 24 hours to prevent data loss in the event of a system failure. | No |  |
# 2. System Design

## 2.1. Deployment View

![Image](https://github.com/user-attachments/assets/f196171a-6d8b-4e31-a852-392f185b5a83)


---

## 2.2. Implementation View

![Image](https://github.com/DorianAlejandroGuisaoO/Taller3_P1_IA/blob/b9694e15f06b7901e335622fc7b72168284b6ad1/DIAGRAMA%20COMPONENTES.jpg)


---

## 2.3. Data Model

![Image](https://github.com/DorianAlejandroGuisaoO/Taller3_P1_IA/blob/a270bcd2b74bd4c527ff7fb52c1c3b8e5878a9cb/Diagrama%20Datos%20Akua.drawio.png)


---
# 3. Usability analysis 
[Perform a usability analysis of the solution. Capture information of two or three users interacting with the solution and fill in the following table.]

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|------------------------|-----------------------------|----------------------------------------|
| When users write a review, they have to type a lot of text. It would be better to have predefined filter options or rating categories instead of just a text box. | Implement a more organized review system with rating categories and predefined tags that users can select. Leave an optional field for them to add extra comments if they want. | Yes |
| Users got confused navigating between their saved routes and visited places. The menu is not very intuitive. | Reorganize the user dashboard with clear sections and visual icons. Create a unified "Dashboard" section with tabs for "Planned Routes" and "Visited Places". | Yes |
| Users said that when they added a new review to a place that already had a rating, the average wasn't calculated correctly. For example, if a place had 4.90 and they added a 3-star review, the rating ended up at 3.0 instead of averaging both. | Modify the rating update function to take the initial rating into account as one vote and calculate the correct average with all reviews. So if a place has 4.90 and someone gives it 3 stars, the new rating would be (4.90 + 3) / 2 = 3.95. | Yes |
| When generating a route with AI, users wanted to see the journey on Google Maps but only the destination city appeared. They didn't know how to get there or what stops to make during the trip according to the generated itinerary. | Implement a method that automatically extracts the places mentioned in the AI itinerary and adds them as waypoints in the Google Maps URL. This way the route would show: current location → destination city → place 1 → place 2, etc., in chronological order of the itinerary. | No |
| When viewing details of a generated route in the modal, the format displayed differently depending on how many days the trip was. 1-day routes looked different from 3 or 5-day routes, with some days appearing without line breaks and all together, making it hard to read. | Create a JavaScript script that normalizes the text format coming from the AI, automatically adding line breaks after numbers and dashes, and always applying the same visual style with consistent colors (titles in red, keywords in orange, normal text in gray). | Yes |

# 4. Repository


**Project Repository:** [https://github.com/Luisagudelo372/Akua](https://github.com/Luisagudelo372/Akua)

# 5. Video

https://youtu.be/290nuFeFM4s

# 6. Project Management

## 6.1. Backlog
**Backlog link:** [https://github.com/users/Luisagudelo372/projects/2](https://github.com/users/Luisagudelo372/projects/2)

