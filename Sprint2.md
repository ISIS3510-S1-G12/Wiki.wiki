<h1 align="center"> Sprint 2 </h1>


<h2 align="center">Microsprints deliverables:</h2>

<p align="center">
  <a href="MS6"><img src="https://img.shields.io/badge/MS6%20-82d8d2?style=for-the-badge&logoColor=white" alt="MS6"></a>
  <a href="MS7"><img src="https://img.shields.io/badge/MS7%20-8288d8?style=for-the-badge&logoColor=white" alt="MS7"></a>
</p>

# Business Questions

## Swift

# BQ 1: What is the average amount of time that users spend in the app per session?

**Type:** 1

**Rationale:**
Average session duration is a core engagement signal. It helps detect whether users find value quickly or spend too long deciding, which can indicate friction. Tracking this metric over time allows us to assess the impact of UX changes, releases, and marketing campaigns.

**Implementation:**

Firebase Analytics automatically records session lifecycle and engagement via session_start and user_engagement, so this metric is available out of the box. In the Analytics dashboards you can see Average engagement time per session, track its trend over time, and apply the built-in filters and comparisons, so no extra code or custom timers needed.


| Firebase Event     | Purpose                                    | Trigger                                                |
|--------------------|--------------------------------------------|--------------------------------------------------------|
| session_start    | Marks the beginning of a new user session  | When the app opens or returns from background          |
| user_engagement  | Records foreground active time             | Automatically emitted periodically                     |
| session_end      | Ends the current session                   | When the app is closed or inactive for >30 minutes     |

<img width="898" height="523" alt="image" src="https://github.com/user-attachments/assets/9512dab8-d8f4-4494-8f8f-1292d751a2ae" />


 ### Results
According to **Firebase Analytics**, the metric **"Tiempo de interacción medio por usuario activo"** (*Average engagement time per active user*) shows:

- **Average engagement time:** 13 minutes and 18 seconds  
- **Average sessions per user:** 1.9

On average, each user interacts with the app for about **13 minutes per session**, opening it almost **two times per analyzed period**.  

### Interpretation: These results indicate **good engagement**, suggesting that users spend time exploring **offers, restaurants, and reviews** rather than quickly exiting.

For the BQ 2 and 3 we used this query from BigQuery:
<img width="862" height="464" alt="image" src="https://github.com/user-attachments/assets/0c57a01a-9a61-461f-82fc-0897926bb5ca" />


# BQ 2: Which parts of the app do users spend the most time on?

**Type:** 5

**Rationale:**  

Understanding which screens or sections capture the most user attention (for example, Home, Restaurant Detail, Favorites, Offers, or Reviews) helps identify where users find the most value.

**Implementation:**  

In the Swift app, each main view logs screen events to Firebase Analytics to measure engagement time per section.
This was implemented by adding custom tracking to the .onAppear and .onDisappear lifecycle methods of every main SwiftUI view, such as UserHomeView, FavoritesUserView, OffersUserView, and UserRestaurantDetailView.

 **Results (from BigQuery)**
| screen_name | num_events | total_minutes | avg_seconds_per_screen |
|-------------|------------|---------------|------------------------|
| /users      | 6          | 32.05         | 320.49                 |

Firebase automatically labeled the Home screen as /users, which corresponds to ScreenName.home in our Swift code.
This result shows that users spend about 32 minutes total (Around 5 minutes per session) on the Home screen, confirming that it’s the main hub where they explore restaurants, detail restaurants and dishes.


# BQ 3: Do users spend more time in certain parts of the app?

**Type:** 5

**Rationale:**
By identifying which screens receive the most attention, we can validate user navigation patterns, detect friction, and prioritize improvements in underused areas.

**Implementation:**
We use Firebase Analytics to compare Average engagement time by screen and by section. BigQuery, to obtain precise feature-level dwell times. The implementation builds directly on the tracking already set up for BQ2.
Each main view in the Swift app, such as UserHomeView, UserRestaurantDetailView, FavoritesUserView, and OffersUserView, uses .onAppear and .onDisappear to send analytics events through the AnalyticsService.

**Results:**
Currently, the dataset includes engagement data primarily for the Home screen (/users), which corresponds to ScreenName.home in Swift.
This indicates that most user attention and interaction occur in the Home view, where users explore restaurants, dishes, and detail options.

## Flutter


# BQ 4: How many devices have granted location access to the app?

**Type:** 1  

**Rationale:**  
Measures the adoption of critical permissions (location), which are necessary to enable key features like proximity to restaurants and maps. A low percentage may indicate privacy concerns or unclear value communication to users.

**Implementation:**  
Track permission status via Firebase Analytics or a custom event. When the app requests location access, log an event such as location_permission_granted with a parameter status (granted, denied, permanently_denied).  
<img width="452" height="597" alt="Captura de pantalla 2025-10-04 234620" src="https://github.com/user-attachments/assets/e4c2c819-9b76-44ed-a80b-66d6e4d5669f" />
<img width="445" height="597" alt="Captura de pantalla 2025-10-04 234634" src="https://github.com/user-attachments/assets/cbe078e7-2549-4e1c-bd29-200a673c4ce5" />


*Event:* location_permission_granted1  
*Parameter:* status → granted  
*Session Parameter:* ga_session_number → 1

*Results:*
- 1 user has granted location permission successfully.  
- The event was logged correctly based on the implementation.  
- This confirms that the analytics setup for tracking location permission status is working as expected.

# BQ 5: What is the relative frequency of interactions with the Offers tab compared to the Restaurant Map when users choose where to eat?

**Type:** 3 

**Rationale:**  
Informs whether to prioritize improvements in the Offers tab or the Map based on where users decide most. If Offers drives more decisions, enhance deals and personalization; if Map dominates, optimize navigation and map performance.

**Implementation:**  
Log custom events like offers_tab_selected and map_tab_selected whenever users enter those sections.  
Add an event restaurant_selected with a parameter source (offers, map, search, etc.) to identify where the choice originated.  


# BQ 6: Which features are students using the least in the app (e.g., Favorites, Review History, Chatbot)?

**Type:** 3  

**Rationale:**  
Identifies underused features that could be improved, redesigned, or removed to streamline the app and focus on high-value interactions. Understanding feature usage among students supports better alignment with their needs.

**Implementation:**  
Track tab selections through Firebase Analytics using a custom event. Each time the user switches tabs via the TabController, log an event named tab_selected with a parameter tab_name (e.g., home, offers, favorites). This allows you to monitor how many times each tab is accessed. In Firebase Console, you’ll see the tab_selected event along with the parameter values for each tab, making it easy to analyze user interaction across different sections of the app and where the user spends the least amount of their time.
   
<img width="453" height="585" alt="Captura de pantalla 2025-10-04 233940" src="https://github.com/user-attachments/assets/8a775208-e5b3-4f8f-bba5-1699548643db" />   

<img width="449" height="595" alt="Captura de pantalla 2025-10-04 233957" src="https://github.com/user-attachments/assets/7a4344ff-5a52-4da6-bbf0-c0aa598abd81" />



# List of implemented features

# Implemented Features

##  User Side

### Authentication & Session
- **Login / Register:**  
  Users can register or log in using Firebase Authentication.  
  The session persists across views (Singleton pattern).  


### Section 1 – Home (Map & Restaurants)
- **Map View (Sensor – GPS):**  
  Integrates OpenStreetMap tiles as external service.  
- **Restaurant Detail View:**  
  When selecting a restaurant pin, user can see restaurant photo, description, and actions:
  - **Add Favorite:** Adds restaurant ID to user’s favorites collection.
  - **Remove Favorite:** Removes the restaurant from favorites.
  - **Visited Button:** Marks restaurant as visited.
  - **People (Smart Feature – Bluetooth - Context Aware):**  
    Detects nearby devices to estimate occupancy and display “people in restaurant”.
  - **Do a Review (Camera Sensor):**  
    Opens a form where user can write a review and optionally take or upload a photo.  
    Uses Firebase Storage.
- **Meal Time Notification (Type 2):**  
  Shows alert at top of home screen (Breakfast / Lunch / Dinner) according to user’s local hour.

###  Section 2 – Favorites
- **Favorites List:**  
  Displays all favorite restaurants of the logged-in user.  
  Updates in real time when a restaurant is added or removed.
- **Favorites Notifications (Analytics & Smart Feature):**  
  Shows statistics such as:
  - Total favorites.
  - Favorites with active offers.
  - Percentage of favorites with offers.
  - List of restaurants with offers today.

### Section 3 – Offers
- **Offers Feed:**  
  Aggregates all current offers from restaurants registered in the app.  
  Each offer shows name, discount, and expiration date.
- **Type 2 Question Integration**  


###  Section 4 – Reviews
- **User Reviews List:**  
  Displays all reviews written by the current user.  
  Auto-refreshes when a new review is created (Observer pattern).  
- **Image Uploads (Sensor / External Service):**  
  Each review may include an image uploaded to Firebase Storage.

---

##  Restaurant Side

###  Authentication & Session
- **Login / Register for Restaurants:**  
  Restaurants authenticate via Firebase Auth; session persists.

### Section 1 – Menu
- **Add New Dish:**  
  Form to create and upload a new dish.  
  Once created, the dish appears in the restaurant’s own menu list.
- **View Menu:**  
  Displays all dishes belonging to the logged-in restaurant.

###  Section 2 – Offers
- **Create Offer:**  
  Button to create a new offer.  
- **View Offers:**  
  Displays all offers created by the restaurant.  
  Updates dynamically after each addition.

### Section 3 – Reviews
- **Restaurant Reviews View:**  
  Shows all reviews made by users for this restaurant.  

---

##  Notifications Summary
| Type | Context | Description |
|------|----------|-------------|
| **Favorites Summary** | User Side | Alerts about favorites count, favorites with offers, % favorites with offers, and restaurants with offers today. |
| **Meal Time Reminder** | User Side | Push/in-app alert suggesting “Breakfast”, “Lunch”, or “Dinner” according to current hour (Type 2 Question). |

---

##  Integrations & Analytics

- **Sensor usage:** GPS (Map), Camera (Review photo).  
- **Smart features:** Bluetooth crowd estimation.  
- **External services:** OpenStreetMap tiles (Map), Firebase (Auth, Firestore, Storage, Analytics).  
- **Analytics events** 
---

## Sprint 2 Requirements

| Requirement | Implemented Feature(s) |
|--------------|------------------------|
| (a) Sensor in the phone | Camera in Reviews, GPS in Map |
| (b) Type 2 Question 1 | Save offers and user budget  |
| (c) Type 2 Question 2 | Meal time alert (Breakfast/Lunch/Dinner) |
| (d) Type 2 Question 3 | Favorites notification |
| (e) Type 2 Question 4 | Add visited button and notification |
| (f) Context aware | Bluetooth|
| (g) Smart feature | Bluetooth “People” count |
| (h) User authentication | Firebase Auth  |
| (i) External service | OpenStreetMap  |

---



# Analytics pipeline

<img width="800" height="200" alt="Diagramas - Analytics Pipeline" src="https://github.com/user-attachments/assets/dd4df90e-7946-446d-a833-eb4e8f5fff40" />

Link: https://lucid.app/lucidchart/25e76a2a-9da3-47b2-9b32-5c91c69af890/edit?viewport_loc=-2573%2C-1684%2C4117%2C1837%2C0_0&invitationId=inv_d6890c4d-90e0-44cd-878c-b58ab346bd77

The analytics pipeline begins with user interactions in the SUMAQ app and the app logs structured events to Firebase Analytics. From there the data follows two complementary paths. One path syncs to Google Analytics where engagement indicators such as session metrics and screen performance are visible in the standard dashboard for fast monitoring and trend tracking. The other path exports raw events to BigQuery where data is stored and transformed to clean fields, enrich with attributes, compute derived measures such as dwell time by feature and cohort retention, and verify data quality.

The diagram is useful because it makes this flow easy to understand at a glance. It shows the sources of events, the two data paths, and the points where teams consume information. By mapping responsibilities and interfaces it aligns product, engineering, and analytics on the same vocabulary and reduces ambiguity about where each metric is produced and where it is visualized. It also helps plan ownership and troubleshooting since it is clear which step feeds which system and where to look if a number is missing or incorrect.


# Architectural Design

## Database



### Entity Relationship (ER) Diagram

<img width="1640" height="650" alt="diagramas e r - moviles sin post it (2)" src="https://github.com/user-attachments/assets/890c6624-2b64-443c-9dc8-8da3613e3eb2" />



The ER diagram provides a concise and clear view of SUMAQ’s information structure. It identifies the core entities: Users, Restaurants, Dishes, Offers, Reviews, Visits, and Chatbot Interactions with their key attributes and the relationships among them (e.g., one Restaurant has many dishes and Offers, one user writes many Reviews). The cardinalities clarify permissible multiplicities (one-to-many, many-to-one) and thus reveal business rules: reviews are attributable to a single restaurant and user, visits are time-stamped, user-restaurant events, offers are issued by restaurants within validity windows, etc. We produced the ER diagram to serve as a shared conceptual schema for the team because it fixes a common vocabulary, clarifies the meaning and boundaries of each concept, and exposes omissions or overlaps early. By making constraints and associations explicit, it supports sound reasoning about data integrity and consistent extensions of the model as the app grows. In short, the ER diagram is important because it formalizes the domain in a precise, visual form that aligns the team and sustains a coherent, evolvable information structure.

### Firestore Database

<img width="700" height="200" alt="Captura de pantalla 2025-10-02 144550" src="https://github.com/user-attachments/assets/1fa112c3-cc9c-4a8b-a040-717855ab39f0" />

Firebase is a strong choice for SUMAQ’s backend because it provides a cloud-native, serverless environment that integrates authentication, real-time database updates, file storage, and hosting in one platform. For a mobile app like this, the main advantages are real-time synchronization (restaurant menus and offers update instantly for all users), scalability (it can handle growth in the number of students and restaurants without complex server setups), offline support (data is cached on the device and synced later), and secure access rules (fine-grained control over who can read or write).

In modeling the data, we decided to use references instead of embedding for foreign keys. This means, for example, that a Review document stores a reference to the User and the Restaurant, rather than containing all their data inside. The reason is that references avoid data duplication, keep documents small, and make updates consistent. For example, if a restaurant changes its name, we update it once, and every review still points correctly to it. References also reflect the logical relationships in the ER diagram (one-to-many, many-to-many), and they support independent lifecycles. In short, referencing keeps the database clean, consistent, and easier to maintain as the app grows.


## Architecture

### Components Diagram

<img width="800" height="600" alt="Diagrama de componentes - Página 1 (7)" src="https://github.com/user-attachments/assets/989beeaf-8cbd-4668-b571-6acd5c434ca1" />



The updated component diagram gives a clear high-level picture of how SUMAQ operates and how the pieces connect. The user and restaurant interface adapts its look according to the role and authenticates through Firebase Authentication, which in turn relies on the Firebase Auth API. Core domain components include Restaurants, Menu or Dishes, Offers, Reviews, and Favorites. Offers and Reviews attach to Menu or Dishes because every promotion or review references a specific dish. All of these components read and write to the same app database, and Reviews also uses Firebase Storage to store the images that users attach to their comments. The interface consumes map data from the Open Street API. Notifications are delivered through the Firebase Notifications API so features like Favorites or Offers can trigger messages to the right audience. Usage data flows to Firebase Analytics and from there into the analytics pipeline where it can be analyzed and visualized to answer business questions.

The value of this diagram is that it acts as a conceptual map for both the Swift and Flutter implementations. It shows which component talks to which service, where data lives, and how cross-cutting concerns like authentication, storage, analytics, and notifications tie the system together. Because it stays at a general level and does not describe files or folders, it aligns teams on the same set of components, dependencies, and data flows and it provides a stable guide for consistent development across platforms.


### System Architecture Diagram
<img width="820" height="600" alt="Captura de pantalla 2025-10-04 a la(s) 12 55 37 p m" src="https://github.com/user-attachments/assets/c8d754e8-e5d2-4250-b28b-c4a01da85584" />


### 1. Users and Mobile Application Layer
- Users and Restaurants interact through a mobile application built using **Flutter** (cross-platform framework) and **Swift** (for iOS integration).  
- The mobile app serves as the main interface for all interactions, such as browsing restaurants, managing user profiles, and viewing promotions.  
- All events and user actions are logged for analytics and operational purposes.

### 2. Backend Platforms
The backend infrastructure relies on **Firebase** services:

- **Firebase Database (Firestore)**  
  Stores all application data, including users, restaurants, favorites, visits, and reviews.  
  Enables real-time data synchronization between users and devices.

- **Firebase Storage**  
  Manages images and other media assets (e.g., restaurant photos, user avatars, and offer images).

These services provide scalability, reliability, and low-latency data access for the application.

### 3. Analytics Platforms
- **Firebase Analytics** tracks user interactions, feature usage, and key engagement events within the app.  
- Analytics data is automatically exported to **BigQuery** for further analysis and reporting.  
- **BigQuery** allows the creation of custom queries and dashboards to gain insights into user behavior, engagement, and loyalty.

### 4. Notification Services
- **Firebase In-App Messaging** sends contextual messages and recommendations directly within the app to enhance user engagement.  
- **Push Notifications** are sent to users’ devices to deliver alerts, promotions, or reminders even when the app is inactive.


## Swift

### MVC
<img width="720" height="260" alt="Diagrama en blanco (1)" src="https://github.com/user-attachments/assets/9a25a8f1-58f9-4ef0-baf2-955f655497b8" />

<img width="245" height="368" alt="Captura de pantalla 2025-10-04 a la(s) 4 52 32 p m" src="https://github.com/user-attachments/assets/0c0520f6-da21-4ee0-b45d-730e84d64a70" />


The Swift app follows the MVC pattern to keep responsibilities clean and the codebase easy to reason about. Views are lightweight UI layers that render data and forward user actions. Controllers receive those actions, coordinate logic and services (e.g., calling Firebase/Auth, Firestore, Storage or location APIs), and update or invoke the Model. Models hold the domain data and rules, when the Model changes, it notifies the Controller, which then updates the UI. The diagram is not a formal artifact, but a visual sketch illustrating the flow from user actions to the controller and then to the model. When the model changes, it updates the view through the controller, with examples of the concrete classes used. We chose MVC because it enforces separation of concerns, reduces coupling, improves testability, supports parallel work across the team, and aligns with common iOS development practices, making onboarding and maintenance simpler. The diagram’s utility is to give a clear, high-level picture of how the project is structured and how responsibilities interact, so everyone shares the same mental model before diving into files or implementation details.

### Singleton

<img width="450" height="400" alt="Diagrama en blanco (2)" src="https://github.com/user-attachments/assets/9bccf9c3-3fa0-4616-8bb0-90914164afa1" />

In the Swift app we apply the Singleton pattern for components that must be globally unique and consistently shared across the interface, so there is a single source of truth that many views can read from and react to. This is appropriate for cross-cutting state and services that coordinate behavior throughout the app, such as authentication status, user role and lightweight profile or cache. The diagram illustrates this with the session as an example: views like ContentView, FavoritesUserView, RestaurantHomeView and the TopBar all access the same controller, which holds one shared instance, so updates happen in one place and every screen stays in sync. Centralizing responsibilities in this way reduces duplicated state, prevents conflicting copies, and makes side effects like sign in or sign out easy to reason about. It also allows the UI to update predictably when the shared state changes. We use the pattern selectively for truly global concerns to keep coupling reasonable and to maintain testability through protocol-based abstractions and mocks. The diagram is a conceptual sketch that communicates this design choice at a high level and explains why one shared instance with many consumers leads to simpler and more reliable behavior.


### Repository
<img width="625" height="270" alt="Diagrama en blanco (3)" src="https://github.com/user-attachments/assets/93731e93-9f4b-475e-8c80-30500ccbbba6" />

In the Swift app we adopt the Repository pattern to isolate domain logic from data-access details. A repository offers a clean set of operations over domain models, while hiding Firestore specifics, network calls, paging, and caching. We use this approach across core aggregates such as dishes, users, restaurants, offers, and reviews, so controllers interact with a stable, testable interface instead of scattering Firebase code through the UI. The diagram grounds the idea with the reviews case: a Reviews Repository coordinates a Query Object (to construct reusable, composable Firestore queries) and a Data Mapper (to translate between Firestore documents and Review domain objects). Controllers like "ReviewController" or views such as "AddReviewView" call the repository to persist or query, and the repository handles the translation and data access behind the scenes.

This separation brings clear benefits because it reduces coupling to Firestore, improves unit testing via mock repositories, centralizes error handling and performance concerns, and keeps models independent of serialization formats. The diagram is intentionally general and technology-agnostic, it shows the flow and responsibilities rather than files or folders, so the same structure can be read and applied to dishes, users, restaurants, or offers. Its value is to make the boundary between domain and persistence explicit, align the team on where queries and mappings live, and provide a consistent blueprint for evolving the data layer without disrupting the rest of the app.


### Observer
<img width="430" height="215" alt="Captura de pantalla 2025-10-03 234626" src="https://github.com/user-attachments/assets/458c4603-8f94-47c0-a9c5-077b237699e2" />


<img width="525" height="90" alt="Captura de pantalla 2025-10-03 234753" src="https://github.com/user-attachments/assets/dfde04d5-9cf3-490d-afec-8c085689d8b3" />

We incorporate the Observer pattern through NotificationCenter with a small taxonomy of domain events. The first capture shows an extension of Notification.Name where we define well named events such as "authDidRegister", "authStateDidChange", "userFavoritesDidChange", "userReviewsDidChange", and "reviewDidCreate". These names act as the subjects to observe. Any view or controller can register as an observer for the events it cares about and receive callbacks when those events are posted. The second capture shows a concrete example in the reviews flow. After a review is successfully created, we post "userReviewsDidChange" and "reviewDidCreate". Observing screens like a reviews list or a restaurant detail page receive the notification, refresh their data on the main actor, and the UI stays consistent without direct references between the components that produce the change and the components that render it.

Using the Observer pattern is a good fit here because review creation, favorites changes, and authentication transitions are cross cutting concerns that affect many parts of the app at once. Broadcasting events through NotificationCenter enables one to many updates, reduces coupling between modules, and supports independent evolution of features. It also improves testability, since observers can be attached in tests to verify that events are emitted at the right moments. By keeping event names centralized and descriptive, and by posting on the appropriate thread, we preserve clarity and predictability. Although the example focuses on reviews, the same mechanism applies uniformly to authentication, favorites, crowd scan status, and other global state changes, giving the project a consistent and scalable way to propagate updates.


## Flutter

### MVVM
<img width="80%"  alt="Diagramas - Página 7" src="https://github.com/user-attachments/assets/f9a39e8c-9157-454f-8ee5-d561084f69dd" />

<img width="30%"  alt="Captura de pantalla 2025-10-04 a la(s) 7 36 34 p m" src="https://github.com/user-attachments/assets/03c0de1e-778b-4c52-8608-b2db9aca5ce0" />

The Flutter app follows the MVVM (Model–View–ViewModel) pattern to maintain a clean separation of responsibilities and ensure scalability across the project.Views are the UI components such as UserOffersPage, UserHomePage, and RestaurantOffersPage that display data and forward user interactions. They remain lightweight, containing no business logic. Instead, they observe and react to changes in the ViewModel state.
ViewModels act as intermediaries between the UI and the underlying data models. Each ViewModel (for example, UserViewModel, RestaurantViewModel, OfferViewModel) holds the presentation logic, transforms raw data into UI-ready state, and exposes observable properties to the View. When users trigger actions such as selecting an offer or submitting a form, the ViewModel processes these UI events, updates the Models as needed, and emits updated data back to the View.Models contain the core business entities and rules, such as UserModel, RestaurantModel, OfferModel, or ReviewModel. They represent the source of truth for the domain layer and notify the ViewModels of model change events. This ensures that when data updates (for example, when new offers are fetched or a restaurant is reviewed), the ViewModel automatically reflects the changes and the View rebuilds accordingly.

### Repository

<img width="80%" alt="Diagramas - Página 8" src="https://github.com/user-attachments/assets/d2f51643-4d70-47d8-b1cd-cf49d1845973" />

The Flutter app uses the Repository Pattern to separate data access from presentation logic and maintain a clean architecture. The Restaurant ViewModel, used by RestaurantHomePage, interacts only with the Restaurant Repository to fetch or persist data. It never communicates directly with Firebase.

The Restaurant Repository manages all Firebase operations through two internal components:  
- Query Object: Builds and executes Firebase queries, for example fetching restaurants or offers.  
- Data Mapper: Converts Firebase documents into app models like RestaurantModel or OfferModel and maps data back when saving.

The Firebase Datastore handles actual storage and retrieval. The Repository coordinates reads and writes, keeping Firebase logic isolated from the ViewModel.

### Strategy

<img width="80%"  alt="Diagramas - Página 9 (1)" src="https://github.com/user-attachments/assets/1006760a-7507-47b7-be6c-8785e3cad856" />

The Flutter app applies the Strategy Pattern to handle different restaurant filtering behaviors in a flexible and extensible way.The Filter Context acts as the entry point for filtering operations. It maintains a reference to a specific filtering strategy and delegates the filtering logic to it. This allows the filtering behavior to be changed dynamically at runtime without modifying the context itself. The abstract class RestaurantFilter defines the common interface for all filtering strategies, exposing the execute() method that each concrete strategy implements differently.The strategies implemented an used are:return restaurants that currently have active offers, return restaurants without active offers.

### Observer

<img width="80%"  alt="Diagramas - Página 10" src="https://github.com/user-attachments/assets/3ce3c1f0-f10f-472d-8449-2b83750957cb" />



<img width="40%" alt="Captura de pantalla 2025-10-04 a la(s) 7 34 54 p m" src="https://github.com/user-attachments/assets/299cff7d-190d-4304-bd16-c5d215a37cba" />

The Flutter app uses the Observer Pattern to keep the user interface automatically updated when data changes in the ViewModel. In this diagram, the RestaurantViewModel acts as the subject or observable. It holds the application state related to restaurants and exposes a mechanism to notify observers whenever that state changes. When the ViewModel’s data is updated, it calls notifyListeners(), triggering updates in all registered observers.

The RestaurantHomePage acts as the observer. It listens to changes in the RestaurantViewModel and rebuilds its UI whenever new data is emitted. This ensures that the screen always displays the most recent restaurant information without manual refreshes or redundant logic.

This pattern promotes a reactive data flow, where the View reacts automatically to model changes. It also reduces coupling between the UI and the business logic, since the ViewModel does not need to directly manipulate the View. Flutter’s built-in ChangeNotifier and Consumer widgets implement this pattern natively, making it an ideal fit for ViewModel-driven architectures.


# Implemented views

# Swift 

There are more views implemented, but these are the main views:

##  User Side

| Section | View (SwiftUI) | Responsible |
|---|---|---|
| Role Choice | ChoiceUserView | Gabriela Escobar | 
| Auth | LoginView | Gabriela Escobar |
| Auth | RegisterView | Gabriela Escobar |
| Auth | LogInAndRegisterView | Gabriela Escobar |
| App Entry | ContentView | Gabriela Escobar |
| Home (Map) | HomeUserView | Maria Pinzon |
| Home (Map) | OSMMarkView | Maria pinzon |
| Restaurant Detail (User) | UserRestaurantDetailView | Maria Pinzon |
| Restaurant Detail (User) | DetailRestauFromUserView | Maria Pinzon |
| Restaurant Detail (User) | PeopleNearbyView | Maria Pinzon |
| Restaurant Detail (User) | AddReviewView | Rodrigo Paz |
| Favorites | FavoritesUserView | Rodrigo Paz |
| Favorites | FavoritesNotification | Rodrigo Paz |
| Offers | OffersUserView | Maria Pinzon |
| Reviews | ReviewHistoryUser | Rodrigo Paz |

---

## Role Choice
<img width="280" src="https://github.com/user-attachments/assets/2bdd3ef5-1747-4c58-8293-bd4fab0f71d1" />

## Auth

### Register
<img width="280" src="https://github.com/user-attachments/assets/621a4fb6-d903-4680-9e4c-f0ad51ad3c28" />

### Login
<img width="280" src="https://github.com/user-attachments/assets/e1cbb99e-6cce-494c-9148-1569c7d07bdf" />


## Home
<img width="280" src="https://github.com/user-attachments/assets/beffab7f-1507-496e-a82b-5ad0fb40525b" />


## Restaurant Detail  
### Home Detail
<img width="280" src="https://github.com/user-attachments/assets/4dece3ed-1b1f-4ec0-a87d-f71a4667be5d" />  
<img width="280" src="https://github.com/user-attachments/assets/1d4f567d-0f29-437e-9a37-3290aa004ea1" />


## Offers Detail
<img width="280" src="https://github.com/user-attachments/assets/a0cc94af-233f-457b-85d2-1e9754596573" />


## Reviews Detail
<img width="280" src="https://github.com/user-attachments/assets/c77a27fe-4f0c-4375-b313-6e0e3ed8bcab" />  
<img width="280" src="https://github.com/user-attachments/assets/83a657d2-e193-428e-9fa0-cadf41b4a82f" />


## Favorites
<img width="280" src="https://github.com/user-attachments/assets/5da477d2-a5de-4a94-bcd1-b19499152e99" />


## Offers
<img width="280" src="https://github.com/user-attachments/assets/28b82c32-e03a-48db-92e7-083100b7feda" />


## Review History
<img width="280" src="https://github.com/user-attachments/assets/771c0481-cb5f-413a-a39b-ee9d570bd276" />



##  Restaurant Side

| Section | View (SwiftUI) | Responsible |
|---|---|---|
| Home  | RestaurantHomeView | Gabriela Escobar |
| Home | NewDishView | Rodrigo Paz|
| Offers | RestaurantOffersView | Maria Pinzon |
| Offers | NewOfferView | Maria Pinzon|
| Reviews | RestaurantReviewView | Rodrigo Paz  |

## Auth

### Register
<img width="280" src="https://github.com/user-attachments/assets/f680cc61-1d7d-4caf-a0d8-0b5eb887d3f5" />

### Login
<img width="280" src="https://github.com/user-attachments/assets/9e7a4e49-3c25-4fc9-8f4a-d13278ec6cdf" />


## Home
<img width="280" src="https://github.com/user-attachments/assets/b43f2898-0154-4730-9246-0f94cfb232ea" />  
<img width="280" src="https://github.com/user-attachments/assets/3d2eb539-4cba-42fd-ba7e-7b9006cbe605" />


## Offers
<img width="280" src="https://github.com/user-attachments/assets/321fb9c3-9b1c-4dcf-94d9-76660a83b7a3" />  
<img width="280" src="https://github.com/user-attachments/assets/0d169220-5d84-4437-a9b5-b3aeb1218e86" />


## Reviews
<img width="280" src="https://github.com/user-attachments/assets/61b73490-1850-4a96-9349-b9b47bafdcb7" />

# Flutter 

There are more views implemented, but these are the main views:

##  User Side

| Section | View (FlutterUI) | Responsible |
|---|---|---|
| Role Choice | UserPage | Maria Alejandra Londoño | 
| Auth | Login_widget,Register_widget | Maria Alejandra Londoño |
| Auth | User_Login, User_Register | Maria Alejandra Londoño |
| Home (Map) | UserHomePage| Maria Alejandra Londoño|
| Home (Favorites) | UserFavoritesPage | Angelica Ortiz|
| User (Form) | UserFormPage | Angelica Ortiz |
| Home (Offers) | UserOfertasPage| Angelica Ortiz |
| Home (Offers Restaurant) | RestaurantOffersPage | Angelica Ortiz |
| Restaurant Detail (User) | WriteReviewPage | DanielaTorres |
| Home(History Review) | UserReviewHistory | DanielaTorres |


## Role Choice
<img width="280" src="https://github.com/user-attachments/assets/af8804eb-d416-4b41-851f-fd5ff1b79cc4" />  
<img width="280" src="https://github.com/user-attachments/assets/bdea8131-5459-4e2a-a29e-34d289be7aaf" />


## Auth

### Register
<img width="280" src="https://github.com/user-attachments/assets/23fdda33-cdef-4644-9b61-ac0d080e29c5" />  
<img width="280" src="https://github.com/user-attachments/assets/8285df56-29d2-4c19-b0ff-1b339da816ce" />

### Login
<img width="280" src="https://github.com/user-attachments/assets/d65e4019-0dbe-4e73-a14d-927e501969db" />


## Home
<img width="280" src="https://github.com/user-attachments/assets/2150db85-32c5-4f0a-8480-f9fc1ef1bcb0" />  
<img width="280" src="https://github.com/user-attachments/assets/7d6a7f56-f802-412f-8fcb-162ef4a43f57" />

## Restaurant Detail
<img width="280" src="https://github.com/user-attachments/assets/9f6ef01a-a99a-4294-ac64-481dff368e50" />  
<img width="280" src="https://github.com/user-attachments/assets/ce4f00ef-091e-4619-84ec-65fa72568102" />  
<img width="280" src="https://github.com/user-attachments/assets/bc9ad21c-5e15-4a6f-be2f-31ed52084b56" />


## Offers Detail
<img width="280" src="https://github.com/user-attachments/assets/c60a76d2-ec6f-43a0-a2dd-f5c0b85bdb73" />


## Reviews Detail
<img width="280" src="https://github.com/user-attachments/assets/e3524914-c28e-4ad9-ac6a-c0a58298a98d" />


## Favorites
<img width="280" src="https://github.com/user-attachments/assets/cc993e8f-8447-4eba-9c94-5e0b03ee7786" />  
<img width="280" src="https://github.com/user-attachments/assets/e7b44740-b27b-452d-99d6-f59450a57d96" />

## Offers
<img width="280" src="https://github.com/user-attachments/assets/cf119e04-57ef-4c55-99c9-2e9b73a3b81d" />  
<img width="280" src="https://github.com/user-attachments/assets/30879b69-d88b-4c29-91b6-39fce55a4d45" />


## Review History
<img width="280" src="https://github.com/user-attachments/assets/9bb9243d-917a-491f-9601-d6521326e4da" />


##  Restaurant Side

| Section | View (SwiftUI) | Responsible |
|---|---|---|
| Auth |Restaurant_Login, RestaurantRegister | Maria Alejandra Londoño |
| Home (Offers Restaurant) | RestaurantOffersPage | Angelica Ortiz |
| Home (Restaurant) | RestaurantHomePage | DanielaTorres |
| Home (Restaurant) | EditMenuPage | DanielaTorres |
| Home (Restaurant) | DishFormPage | DanielaTorres |

## Auth

### Register
<img width="280" src="https://github.com/user-attachments/assets/104f97f2-d1f8-422e-9326-7e3af865d383" />  
<img width="280" src="https://github.com/user-attachments/assets/b90ddcbd-4fd2-4df7-ad37-07cd16de04fe" />

### Login
<img width="280" src="https://github.com/user-attachments/assets/655104e3-a336-4e3e-90bd-09132f56ecd6" />

## Home
<img width="280" src="https://github.com/user-attachments/assets/0e6d3dce-25d4-4f3e-972a-5a1215be87e0" />  
<img width="280" src="https://github.com/user-attachments/assets/754028ad-fe6f-4b60-9c02-58791cf8c3e0" />  
<img width="280" src="https://github.com/user-attachments/assets/be74d4d2-3d27-4791-867f-d5deb836edcf" />  
<img width="280" src="https://github.com/user-attachments/assets/5a8703bd-431d-4114-8838-c943cc30932b" />


## Offers
<img width="280" src="https://github.com/user-attachments/assets/130fb58f-d240-44b8-a177-54d81e12631d" />  
<img width="280" src="https://github.com/user-attachments/assets/5374972a-f437-4a4e-b951-92636acb8802" />


## Reviews
<img width="280" src="https://github.com/user-attachments/assets/5ec932c6-e7d3-439a-be58-a6b1c31f8fc0" />

---

# Video
https://youtu.be/3sogwCOfHkQ