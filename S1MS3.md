# Deliverable – Brainstorming, Decision, Empathy Maps, Personas, Solution

## 1. Brainstorming Process
Our brainstorming process was structured around the divergent–convergent approach, which allowed us to first expand the range of possible ideas without limits and then gradually refine and narrow them down to the most promising and feasible solutions. This two-step process ensured that creativity was not stifled in the early stages while still guiding the team toward a clear and actionable outcome.

**1. Idea Generation (Divergence):** 

We began by setting up a collaborative virtual board on Lucidchart where all team members could contribute simultaneously. To ensure inclusivity and participation, we used digital post-its as our primary tool for capturing ideas. Each participant was encouraged to write down anything that came to mind, whether it was a fully-formed concept or just a small fragment of a thought. 

The emphasis at this stage was on **quantity over quality**. We explicitly agreed that no idea would be judged, criticized, or discarded during this phase. This rule was crucial for creating a safe space where creativity could flow freely. By removing the fear of rejection, participants felt comfortable proposing bold, unconventional, and even “wild” ideas that might not seem feasible at first glance but could inspire valuable directions later. 

We also noticed that writing ideas independently before discussing them reduced groupthink—the tendency to conform to the first dominant idea that appears. Instead, every team member had the chance to bring their perspective without external influence. Once the board started filling up, the collection of ideas reflected the team’s diverse backgrounds, creativity, and problem-solving approaches.

<img alt="Brainstorming (2)" src="https://github.com/user-attachments/assets/4d13d467-84ae-44f7-80df-e91de21e2cc6" />

***

## 2. Decision Process

**1. Voting and Prioritization:**

Once the board was full of ideas, we moved into a voting phase. Each member was given a ilimited number of votes to allocate to the ideas they believed had the highest potential. This step was essential to transform a large pool of ideas into a more manageable shortlist.

The voting was not just about popularity, but also about sparking discussion and reflection. Seeing which ideas attracted the most support gave us insights into what the team collectively found relevant, feasible, or inspiring. At the same time, ideas that received fewer votes were not discarded outright but kept in the background as potential alternatives.

This prioritization stage helped us filter the brainstorming results down to a smaller set of candidate ideas, preparing us for the next step of convergence and final selection.

<img alt="Brainstorming (1)" src="https://github.com/user-attachments/assets/d7b46822-09ea-4f81-b035-958932051e2c" />

**2. Convergence and Selection:**

In the final stage, we brought the top-voted ideas into a focused discussion and evaluation session. The goal was to converge toward the idea—or combination of ideas—that best aligned with our project goals and user needs.

To guide this decision, we used four complementary criteria:

* **The Rational Choice:** The idea that is the most logical, feasible, and practical to implement with our current resources and constraints.

* **The Most Likely to Delight:** The idea expected to have the greatest positive impact on user experience, making the solution truly valuable and engaging.

* **The Darling:** The idea that the team is most passionate about—because motivation and excitement are crucial for driving a project forward.

* **The Long Shot:** A bold, innovative, or ambitious idea that might be difficult to implement but could yield breakthrough results if successful.

| Category | Ideas |
|----------|-------|
| **The Rational Choice (Logical and Feasible)** | - The app should use a map API to show the events available (including future events). <br> - There should be an easy way to browse for active events. <br> - One should be able to filter for specific sports or specific times. <br> - The app has a profile tab in which the user configures general and specific sport preferences. <br> - A user-rating system for reputation and security purposes. |
| **The Most Likely to Delight (Enhances User Experience)** | - Event discovery and browsing personalized recommendations based on history, location, and skill level. <br> - Profile and community badges or achievements (e.g., “Frequent Player,” “Trusted Organizer”). <br> - Some events may show a skill level range (set on the user profile tab). |
| **The Darling (Team’s Favorite)** | - A waiting list feature where users can register as backup players for specific time slots. <br> - Event management: automatic waiting list when spots are full + calendar integration (Google/Outlook) to schedule events directly. |
| **The Long Shot (Highly Ambitious but Impactful)** | - The app should give users the possibility to create restrictions for events (e.g., gender, age, and maximum number of players). <br> - Your profile and attendance to a certain event could be public or private. |

The following image summarizes the features chosen after this convergence phase, highlighting the ideas that best balance feasibility, user value, and innovation. These selected features represent the foundation for the next stages of our design and development process.

<img alt="convergencia" src="https://github.com/user-attachments/assets/7b374c5f-29c4-4fff-81a2-535f4f09ceb9" />

***

## 3. Empathy Maps

### Empathy Map 1

<img alt="Modern Customer Empathy Map Brainstorm_20250822_114053_0000" src="https://github.com/user-attachments/assets/25681b4b-5164-4f2e-a17d-6bfcf6657054" />

### Empathy Map 2
<img alt="Copia de Modern Customer Empathy Map Brainstorm (1)" src="https://github.com/user-attachments/assets/f242e36f-790d-4d16-95d4-076598605f94" />

### Empathy Map 3

<img alt="Empathy Map " src="https://github.com/user-attachments/assets/a990ca56-2568-4397-b184-c1a748bc7178" />


### Empathy Map 4

![empathymap_PyS](https://github.com/user-attachments/assets/98968999-9ec4-4163-80a0-0e8b34221109)

### Empathy Map 5

<img alt="Empathymap_JuanValencia" src="https://github.com/user-attachments/assets/3176b30e-a2a8-4050-9f51-ae919d8c41bc" />


***

## 4. Personas
### Persona 1
<img alt="Persona Moviles drawio" src="https://github.com/user-attachments/assets/0c398881-2b41-42f8-aaf0-0329a91114bd" />

### Persona 2
![Persona PyS](https://github.com/user-attachments/assets/e0be9ed2-6a2c-40bc-9995-0dd9a16ce823)

### Persona 3


<img alt="Persona drawio" src="https://github.com/user-attachments/assets/799f00fa-52d4-4a20-a180-9ebf7bd19a7b" />


***

## 5. Solution Description

### _Athlo: Your match, your time, your team._

This mobile application, to be developed using Kotlin for Android and Flutter for cross-platform deployment, is designed to address the recurring challenge faced by sports enthusiasts: the difficulty of finding, joining, and managing public or private sports events. By integrating modern mobile development practices with community-driven features, the app ensures accessibility, reliability, and a seamless user experience for both players and event organizers.

At the foundation of the app is an interactive map API integration, which displays sports events available in real time while also offering visibility into upcoming events. This feature was selected because it provides users with an intuitive and location-based method of event discovery, solving the problem of not knowing “where” games are happening. In parallel, the application offers browsing and filtering tools, enabling users to narrow events by specific sports, times, or availability. These features ensure that users spend less time searching and more time participating in activities that fit their schedules and interests.

The user profile system plays a central role in personalization and trust-building. Each profile allows configuration of general preferences as well as sport-specific preferences, such as skill level. Events may also indicate skill ranges, helping participants find games appropriate to their abilities. Users are given the option to make their profile and attendance either public or private, providing control over their visibility and privacy. Furthermore, the app incorporates a badges and achievements system (e.g., “Frequent Player,” “Trusted Organizer”), which recognizes consistent engagement and builds a sense of community. This feature was selected to encourage long-term participation and to foster trust between users.

To support organizers, the app provides event creation and restriction options. Organizers can define parameters such as gender, age, or maximum number of participants. This ensures events are tailored to specific needs and reduces mismatches in participation. Complementing this is the waiting list functionality, which allows users to register as backup players for specific time slots. The system can also automatically promote waitlisted users into available spots when an event is full, minimizing cancellations and ensuring high event attendance. Additionally, the calendar integration with Google and Outlook makes it possible for users to directly schedule and sync events with their personal calendars, eliminating organizational friction.

Security, accountability, and user reputation are addressed through a rating system, where participants can evaluate both players and organizers after an event. This feature was carefully selected to enhance trust within the community, helping users feel more confident about joining games with new participants. Finally, personalized event discovery leverages historical activity, location, and skill level data to recommend suitable events. This feature ensures that the app not only serves as a static event board but also actively assists users in finding the most relevant opportunities.

Together, these features create a comprehensive solution that goes beyond simply listing events. They form a dynamic ecosystem where sports enthusiasts can discover opportunities, connect with others, and manage their participation effortlessly. The selection of Kotlin and Flutter as development technologies ensures both robust native performance and broad cross-platform compatibility, making the application scalable and accessible to a wide audience.