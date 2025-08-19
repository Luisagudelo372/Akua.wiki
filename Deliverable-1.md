# 1. Introduction

### 1.1. Product Perspective
Akua is a web platform aimed at tourists who want to explore a city independently, in a personalized and optimized way. Our goal is to provide relevant information tailored to the user's interests, budget, and time, using artificial intelligence to generate tourist routes, site recommendations, activities, and cost estimates. Unlike traditional travel agencies, Akua puts total control in the hands of the traveler, allowing them to decide how to live their experience.


### 1.2. Product Functions
- **Enter location, travel dates, and budget.**

- **Automatically generate personalized tourist routes with AI.**

- **Recommendations for sites, activities, and restaurants based on interests and location.**

- **Estimate total expenses per route or activity.**

- **View optimized maps and distances.**

- **Reviews and ratings from other travelers.**

- **Include lesser-known places and events to promote more diverse tourism.**
### 1.3. User Characteristics
Our target audience is foreign tourists who want to explore Colombia independently, avoiding rigid and generic itineraries. They are expected to have basic knowledge of web browsing and the use of digital tools, as Akua will be designed to be intuitive and easy to use, even for those with little experience in online travel planning.
### 1.4. Limitations
- **Internet connectivity:** the platform will require a stable connection to display maps, generate routes, and access up-to-date information.

- **Data availability:** the accuracy of the recommendations will depend on the information available in the integrated sources.

- **User autonomy:** the experience will depend on the tourist's willingness to follow or adapt the recommendations offered by the system.

- **Language:** Initially, the product will be available in Spanish and English, with the possibility of expanding to other languages in the future.

---

# 2. References
The development of this project involves expenses associated with the use of external APIs. In particular, the following will be used:
- **An Artificial Intelligence API** to generate personalized recommendations for tourist sites, activities, and restaurants, as well as expense estimates based on the user's budget and preferences.
- **Google Maps API** to obtain accurate location data, calculate optimized routes, estimate distances and travel times.

In terms of development, we will use the following technologies:
- **Django**
 https://docs.djangoproject.com/es/5.0/
- **HTML**
 https://developer.mozilla.org/es/docs/Web/HTML
- **CSS**
 https://developer.mozilla.org/es/docs/Web/CSS
- **JavaScript**
 https://developer.mozilla.org/es/docs/Web/JavaScript
---

# 3. Specific Requirements

### 3.1. Functions
- **FN01** - If the user is not registered, THEN the system must allow new users to register.
- **FN02** - If the user attempts to register, THEN the system must require certain minimum criteria for registration. If these requirements are not met, the user will not be able to register.
- **FN03** - If the user enters incorrect credentials during login, THEN the system should display an authentication error message.
- **FN04** - If the user is logged in, THEN the system must allow the user to save custom routes.
- **FN05** - If the user is logged in, THEN the system should display sites of interest depending on the user's preferences.
- **FN06** - If the user is logged in, THEN the system should allow the user to rate the sites they have visited.
- **FN07** - If the user is logged in, THEN the system must allow them to log out at any time.
- **FN08** - If the user is logged in, THEN the system should provide an AI tool that allows the user to plan their travel route using AI. The AI should provide information on routes, accommodation, and tourist attractions.
- **FN09** - If the user performs a search, the system should filter sites by location, estimated price, type of activity, and ratings from other users.
- **FN10** - If the user is logged in, THEN the system must allow travel routes to be modified at any time.
- **FN11** - If the user consults a site of interest, the system should display reviews and ratings from other users.
- **FN12** - If the user is logged in, THEN the system should use AI to show an estimate of the total cost of visiting each place.
- **FN13** - If the user is logged in, THEN the system should allow them to save a list of places they have already visited.
- **FN14** - If the user is logged in, THEN the system should save their profile information.
- **FN15** - If the user is logged in, THEN the system should allow other users to view their profile.
- **FN16** - While the user is viewing a specific location, the system could display the most recent ratings for that location.
- **FN17** - If the user is logged in, THEN the system should allow users to select their preferences in terms of price range and places of interest.
- **FN18** - If the user is logged in, THEN the system should allow the user to modify or delete their ratings for sites or activities.
- **FN19** - If the user is logged in, THEN the system could allow the user to modify the ratings and information of tourist sites in real time.
- **FN20** - If the user is logged in, THEN the system must allow the user to modify their profile data and search preferences.

### 3.2. Usability Requirements 
- **US01** - The website should display interactive maps that clearly show the location of each point of interest, restaurant, and recommended activity.
- **US02** - The web application should handle errors by providing clear and useful error messages.
- **US03** - The web application must be consistent in all its typography, using the same font family and size hierarchy.
- **US04** - The web application must be responsive to different device sizes without affecting the interactive and complete display of information.
- **US05** - The website should include essential information that is visible at a glance: estimated price, time required, average rating, and distance from the user's current location.
### 3.3. Logical Database Requirements
- **DB01** - All user profiles in the database must have a unique username to ensure data integrity and avoid duplicate accounts.
- **DB02** - The user entity must be related to the routes entity in a 1-to-many relationship, since a user can have up to 10 routes at a time.
- **DB03** - Users will be able to access their saved routes, as they can consult them at any time.
- **DB04** - Passwords stored in the database must be encrypted using encryption algorithms to protect confidential user information.
- **DB05** - The database must be backed up every 24 hours to prevent data loss in the event of a system failure.

### 3.4. Constraints
Akua is designed as an adaptable web platform, designed to offer an optimal experience on both desktop computers and mobile devices. The latest versions of selected technologies and libraries will be used, ensuring they are kept up to date to guarantee security, performance, and compatibility. We must also consider our own time and human resource limitations, which means prioritizing the product's key features: personalized route generation, integration with Google Maps, AI recommendations, and cost estimation. Secondary tasks will only be implemented once the main functionality is complete.

---

# 4. Video

[Video Akua](https://youtu.be/JPozAMlX67o)