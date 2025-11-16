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
| When writing a review, users have to type too much text. It would be better to have predefined filter options or rating categories instead of just a text box. | Implement a structured review system with rating categories (cleanliness, service, value for money, etc.) and predefined tags or filters that users can select. Add optional text field for additional comments. | Yes |
| The search functionality requires users to manually enter many criteria. It's time-consuming and some users aren't sure what to type. | Add quick filter buttons and dropdown menus for common search criteria (budget ranges, activity types, distance). Include popular presets like "Family-friendly" or "Budget travel". | Yes |
| Users found it confusing to navigate between their saved routes and their visited places list. The menu structure isn't intuitive. | Reorganize the user dashboard with clear sections and visual icons. Create a unified "My Trips" section with tabs for "Planned Routes" and "Visited Places". | Yes |
| The map interface doesn't show enough information at a glance. Users have to click on each marker to see basic details like price or rating. | Display tooltip previews when hovering over map markers showing key information (name, rating, estimated price). Add color-coded markers based on category or price range. | No |
| Some users struggled to understand the AI route planner feature and didn't know what information to provide to get good recommendations. | Add a guided wizard or step-by-step form for the AI planner with clear prompts and examples. Include "Quick Plan" templates for common trip types (weekend getaway, family vacation, etc.). | Yes |

# 4. Repository


**Project Repository:** [https://github.com/Luisagudelo372/Akua](https://github.com/Luisagudelo372/Akua)

# 5. Video



# 6. Project Management

## 6.1. Backlog
**Backlog link:** [https://github.com/users/Luisagudelo372/projects/2](https://github.com/users/Luisagudelo372/projects/2)

