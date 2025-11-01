<h1 align="center"> Sprint 3 </h1>


# List of implemented features : same features as in Sprint 2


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
| (b) Type 2 Question 1 | offers and user budget  |
| (c) Type 2 Question 2 | Meal time alert (Breakfast/Lunch/Dinner) |
| (d) Type 2 Question 3 | Favorites notification |
| (e) Type 2 Question 4 | visited  notification |
| (f) Context aware | Bluetooth|
| (g) Smart feature | Bluetooth “People” count |
| (h) User authentication | Firebase Auth  |
| (i) External service | OpenStreetMap  |

---
# Business Questions

## Swift

# BQ 1: What percentage of users who write a review also upload a photo along with it?

**Type:** 3

**Rationale:** This metric evaluates the quality and completeness of user-generated content. It’s not enough to know how many reviews are being written, given that photos make the reviews more valuable within the app and feed visual components like restaurant cards. Measuring the percentage of reviews with photos helps assess both user engagement and whether the imageURL field is being correctly stored in Firestore, especially after implementing offline or eventual connectivity strategies. It can also inform product decisions such as adding photo prompts or improving upload UX.


**Implementation:** The data was obtained from the Reviews collection exported from Firebase to BigQuery using the firestore-bigquery-export extension, which enables direct querying of Firestore data. Since the exported table stores all document change events (IMPORT, CREATE, UPDATE, DELETE), we extracted only the most recent state per review using a CTE with ROW_NUMBER() partitioned by document_name. We then used JSON_VALUE(data, '$.imageURL') to retrieve the photo URL from the Firestore JSON field and calculated the percentage of reviews that included a non-empty image URL. Finally, the result was visualized in a Looker Studio dashboard as the KPI “% of Reviews with Photos.”

<img width="817" height="361" alt="Captura de pantalla 2025-10-31 a la(s) 3 40 02 p m" src="https://github.com/user-attachments/assets/7904832d-057a-4c97-a40d-09826b8df737" />

 ### Results:
The query showed that 34.92% of reviews included a photo, meaning roughly one out of every three users who wrote a review also uploaded an image. This suggests that while users actively engage with the review feature, many still skip adding photos. From a product perspective, this metric highlights opportunities to encourage richer content; for example, by prompting users to attach images, ensuring photo uploads work seamlessly offline, and tracking this percentage over time as a key indicator of user engagement and feature performance.

<img width="276" height="107" alt="Captura de pantalla 2025-10-31 a la(s) 3 39 11 p m" src="https://github.com/user-attachments/assets/c7a8f644-f70c-4aa8-9b04-93115724f7fc" />


# BQ 2: Which restaurants have been added to favorites the most across all users, indicating higher popularity and potential business value?

**Type:** 4 

**Rationale:**  This query identifies which restaurants are most frequently marked as favorites by users. Analyzing this behavior helps infer popularity and business value. Restaurants that attract repeated user interest are potential key partners for promotions, loyalty programs, or featured placement within the SUMAQ app. It also reflects user engagement patterns, supporting decisions on personalized recommendations and offer targeting.

**Implementation:**  Firestore data exported via the Firestore to BigQuery extension. From the Users_raw_latest table, the query extract the list of favorite restaurant IDs for each user, normalize storage formats, and count distinct users per restaurant. Then join the result with Restaurants_raw_latest to retrieve restaurant names and display popularity rankings.

<img width="1112" height="581" alt="image" src="https://github.com/user-attachments/assets/5e574589-64f4-4295-9d37-a767750882a1" />
<img width="1123" height="438" alt="image" src="https://github.com/user-attachments/assets/16220345-3a43-4688-9d03-6517886a426c" />


 ### Results: 

The analysis shows that Wingstop is the restaurant most frequently added to users’ favorites, followed by Crepes & Waffles and Villa Paulina. These three stand out clearly as the top preferred dining options, suggesting higher brand recognition and stronger customer loyalty within the SUMAQ user base. This distribution indicates a concentration of user preference around a established brands, providing actionable insights for potential partnerships, featured promotions, or targeted marketing campaigns.

<img width="806" height="486" alt="image" src="https://github.com/user-attachments/assets/587a238b-9e40-4410-b927-532786e8ff7b" />



# BQ 3: What is the average number of different restaurants explored per using during a single session at home screen?

**Type:** 5 (Type 1 and Type 3) 

**Rationale:** It is Type 5 because it combines Type 1 telemetry and Type 3 feature analysis in one metric. It is Type 1 since it relies on internal event logging of home screen to measure unique restaurants explored per session. It is Type 3 because it evaluates the core discovery feature on the home screen and directly informs product changes such as card ordering, pagination, recommendations, and offer placement. The reason to implement this BQ is to verify that the home screen truly drives exploration, quickly spot technical issues that block browsing, and see how design changes affect real behavior so you can compare versions and decide what to improve next while keeping data aggregated for privacy.


**Implementation:** It was implemented in three main steps. First, the app was instrumented to count how many different restaurants a user opens from the home screen in a session. The app kept a small list during the session and, when the user left the home screen or the app moved to the background, it sent one analytics event with the total number of unique restaurants explored in that session. Second, once the event was arriving in Firebase Analytics, the data was exported to BigQuery. There, a query was created to read those events, extract the value that represents the number of restaurants explored, and calculate the average per session. This query also counted the total number of sessions and users to make sure the results made sense. Finally, the result was taken from BigQuery and displayed in Looker Studio. A simple dashboard was created showing the average number of restaurants explored, how this value changes over time, and comparisons across app versions to quickly detect improvements or drops in exploration.


<img width="898" height="525" alt="Captura de pantalla 2025-10-31 205752" src="https://github.com/user-attachments/assets/69ee8b40-6793-487d-a818-3ea559f1c1aa" />

<img width="639" height="36" alt="Captura de pantalla 2025-10-31 210410" src="https://github.com/user-attachments/assets/5fb2fadc-01dc-40ba-8b1a-ffb1787e73de" />


 ### Results
The result shows that, on average, users explore a little more than two different restaurants each time they interact with the home screen. This suggests the home view is encouraging some level of discovery rather than users clicking only one option and leaving, which is a positive signal for the current design. However, the average is still relatively low, meaning users may be finding what they want quickly or they may not feel motivated to browse more options. As the user base grows, this value can serve as a benchmark to track whether new interface changes, recommendations, or offer placements increase exploration. It is also useful to compare different app versions to ensure updates do not unintentionally reduce engagement with restaurant options.

<img width="474" height="112" alt="Captura de pantalla 2025-10-31 205921" src="https://github.com/user-attachments/assets/cdf9130c-d02e-4de6-a7ef-955e27a4bf09" />



## Flutter

# BQ 4: Which restaurants have the highest loyalty rate, measured by repeat visits within a week? 

**Type:** 4

**Rationale:** 
This question aims to measure customer loyalty by identifying which restaurants receive the most repeat visits from the same users within a one-week period. A higher loyalty rate indicates strong customer satisfaction, good service quality, and affective retention strategies. This insight helps determine which retaurants sucessfully build recurring engagement and can guide others in improving their customer experience. 

**Implementation:**
It extracts all the visits logs from the data base, in order, to group the data by restaurant ID and user ID, then count how many times each user visited the same restaurant within a rolling 7-day window. Then it defines the repeats visits as user who cisited a restaurant 2 or more times in a week. This is used for calculating the loyalty rate per restaurant as: 
Loyalty Rate= (Number of users with ≥ 2 visits in a week/ Total active users in that week) * 100
With this Rate the restaurants are ranked from highest to lowest. 

 ### Results: 
Currently, the application shows  a button that allows them to see the loyatlty rate of each restaurant ordered form highest to lowest rate. On the restaurant side of the application, it shows the loyalty rate of the users for a restaurant on the menu view. 


<img width="387" height="837" alt="Loyalty-user" src="https://github.com/user-attachments/assets/a7a6439e-93a0-4b22-9b16-be7b590e68f9" />
<img width="376" height="827" alt="Loyalty-rest" src="https://github.com/user-attachments/assets/ecc1088c-efbf-4ab8-8a77-553d63e177fe" />


# BQ 5: What percentage of users who add a restaurant to favorites later remove it within the same week? 

**Type:** 3

**Rationale:**
This query analyzes user engagement and retention with the “favorite restaurant” feature in the app.  
By tracking both "add" and "remove" actions from the `favorite_restaurant` event in Firebase Analytics (exported to BigQuery), we can calculate what percentage of users remove a restaurant from their favorites within 7 days of adding it.

This helps understand:  
- How consistently users maintain their restaurant favorites.  
- Whether users are experimenting (adding and removing often) or showing loyalty to a place.  
- Potential UX or recommendation improvements to keep users engaged longer.

**Implementation:**
Each time the user presses the Favorite button, an event named `favorite_restaurant` is logged to Firebase Analytics.  
This event contains three parameters:

`restaurant_id` represents the unique identifier of the restaurant that the user interacted with.  
`action` specifies whether the restaurant was "added" or "removed" from favorites.  
`timestamp` records the exact time when the action occurred in milliseconds since epoch.

The event is triggered every time the user taps the Favorite button in the restaurant detail page.  
When the user adds a restaurant to favorites, the event is sent with the action "added".  
When the user removes it, the same event is sent again with the action "removed".

All these events are automatically exported to BigQuery, where they are used to analyze user behavior, such as calculating the percentage of users who remove a restaurant from favorites within a week after adding it.

<img width="596" height="471" alt="Captura de pantalla 2025-10-31 a la(s) 5 29 56 p m" src="https://github.com/user-attachments/assets/3df5f957-5f29-4ca8-8ffe-9caa4bbcbcd9" />
<img width="746" height="311" alt="Captura de pantalla 2025-10-31 a la(s) 5 30 18 p m" src="https://github.com/user-attachments/assets/09020bcb-7f13-4043-b58f-a2cc8d04487f" />

 ### Results

<img width="439" height="61" alt="Captura de pantalla 2025-10-31 a la(s) 5 50 35 p m" src="https://github.com/user-attachments/assets/9448fc7d-c399-4fcd-8408-86c569125312" />
With this we can see that 75% of the users remove restaurants within a week, so we need to search the reason why this is happening.

# BQ 6: Is interaction with the Bluetooth associated with higher conversion to Visited button within the same session, or with higher screen abandonment. 

**Type:** 3

**Rationale:** This analysis explores whether interacting with the Bluetooth feature leads to a higher probability of pressing the Visited button within the same session, or if it instead causes users to abandon the screen.

The goal is to determine if Bluetooth interaction encourages meaningful engagement (conversion) or if it introduces friction that leads to users leaving before completing the intended action.

Understanding this relationship allows us to evaluate the effectiveness and usability of the Bluetooth feature, and identify if UX or feedback adjustments are needed to improve user flow.

**Implementation:** This analysis was performed in Google Analytics 4 using a Conversion Funnel Exploration.

Create the events in the flutter app

<img width="685" height="388" alt="image" src="https://github.com/user-attachments/assets/3805772f-de23-4016-a820-3f0829223f94" />

<img width="839" height="317" alt="image" src="https://github.com/user-attachments/assets/4c33f711-edc2-48ed-bd2c-09952a9ea467" />


In GA4, go to Explore → Funnel exploration.

Create a new funnel named: Bluetooth to Visited Conversion.

Configure the following steps:

Step 1: bluetooth_click

Step 2: visited_click

Under Funnel options, select:

Funnel type: Closed funnel (users must start at Step 1).

Time window: Within the same session.

Segment: All users.

Run the funnel to visualize:

Total users who triggered bluetooth_click.

Users who completed visited_click afterward.

Drop-off rate (abandonment after Bluetooth).

This setup allows us to see, in real time or aggregated data, how many users transition from Bluetooth interaction to actual visit confirmation.


 ### Results

<img width="2435" alt="Captura de pantalla 2025-10-31 181120" src="https://github.com/user-attachments/assets/9448c934-e711-4c33-b5ee-ed28550f8e76" />

From the funnel visualization, we observed that:

Percentage of users who interacted with Bluetooth proceeded to press the Visited button within the same session.

Percentage  of users dropped off after Bluetooth interaction, without any further engagement.

This indicates that while some users use Bluetooth as part of their path to conversion, a significant portion abandons the screen immediately afterward.
This behavior could suggest confusion about the Bluetooth feature, connectivity issues, or unclear visual feedback once it’s activated.

Improving the user experience around Bluetooth — such as showing clearer status indicators, connection progress, or confirming success — could reduce abandonment and improve overall conversion.


---


# Eventual Connectivity Strategies

# Swift 

### Login

#### Implemented by Maria Alejandra Pinzon

- **Scenario:**  
When the user tries to log in without an active internet connection, the app must handle authentication gracefully, avoiding confusing error messages and offering a clear offline experience.

- **Design Solution:**  
The LoginView integrates Eventual Connectivity detection through a lightweight network validation layer combined with a Keychain based Local Storage strategy.  
If the device is offline, the system attempts an offline login by validating the entered credentials against securely stored offline credentials in the Keychain. When the credentials match, the user is granted access offline, ensuring minimal disruption.  
If they don’t match, instead of displaying a generic red error message, a friendly offline notice appears below the Log In button, explaining that the user can use previously saved credentials or reconnect to verify their account. The notice follows the same visual style used in the other Eventual Connectivity components.

- **Justification:**  
This approach improves user trust and accessibility by ensuring the app communicates network issues in a calm, informative manner rather than through alarming errors. It demonstrates ethical UX design by maintaining transparency about connectivity and data use while empowering users to continue interacting with the app offline when possible. The Keychain ensures that credentials remain private and secure.

<img src="https://github.com/user-attachments/assets/1c4c88de-3f45-4b5a-9ecb-a3e62d730c2e" width="400px" />


##  User Side

### Home

#### Implemented by Gabriela Escobar and Maria Alejandra Pinzon
- **Scenario:** 
The user looses connectivity when they are trying to open the home of SUMAQ.
- **Design Solution:** 
The Home view (UserHomeView) implements Eventual Connectivity through an offline-first approach integrated with Local Storage strategy and Swift Structured Concurrency. Data loading is orchestrated in parallel using a TaskGroup, which concurrently fetches restaurants, initializes the map, and retrieves new-restaurant notifications. When online, the app fetches the latest restaurants from Firestore and updates the local SQLite database asynchronously using a background Task.detached process. If offline, it seamlessly loads cached data from the local database. A real-time internet check determines whether to render the map or display an explanatory placeholder, ensuring that the app communicates the current connectivity state while remaining responsive.
- **Justification:** 
This implementation ensures that the Home screen remains functional and user-friendly regardless of network conditions. By combining async/await with Task Groups, the app achieves true concurrency, allowing independent tasks to execute in parallel while maintaining smooth UI updates on the main thread. The offline cache guarantees that users can still explore restaurant cards when no connection is available, and the map degrades gracefully with an informative message instead of failing silently. This design preserves usability, aligns with the Eventual Connectivity principle of deferred synchronization, and demonstrates a balance between resilience, responsiveness, and user trust.
<img width="385" height="840" alt="image" src="https://github.com/user-attachments/assets/6cdc307d-2921-4901-9729-8a337c8d5786" />
<img width="385" height="840" alt="image" src="https://github.com/user-attachments/assets/486838de-c118-40c0-b69d-230a54e8d55a" />


### Favorites

#### Implemented by Gabriela Escobar
- **Scenario:** 
The user tires to see their favorites restaurants and statistics, without having internet connection. 

- **Design Solution:** 
The Favorites view (FavoritesUserView) was redesigned using an offline-first strategy that integrates Firestore (remote), SQLite (local persistence), and Swift Concurrency (async/await) to ensure responsive and reliable updates. When the user opens the view, data is first loaded from the local SQLite database (LocalStore.shared.favorites) to provide instant feedback, while a background asynchronous Firestore fetch retrieves updated favorites. The remote data is then parsed and sorted using Grand Central Dispatch (GCD) on a background thread, avoiding UI blocking, and the refreshed results are written back to the local database for future offline sessions. If the network request fails, the app gracefully falls back to the cached SQLite data without displaying errors, maintaining a seamless and consistent user experience even under limited or no connectivity.

- **Justification:**  
This approach ensures eventual consistency between local and remote data sources while preserving a responsive interface. Users can still view their previously loaded favorites, even without connectivity, and updates automatically synchronize once the device reconnects.
The use of async/await guarantees non-blocking I/O for Firestore operations, while GCD ensures CPU-bound work (sorting and parsing) is handled off the main thread — providing true multithreading compliance. The implementation satisfies the Eventual Connectivity pattern by: decoupling data access from connectivity status, providing a usable offline experience with cached local data, synchronizing changes automatically when the connection returns, and maintaining user trust and continuity, aligning with mobile UX best practices.
<img width="385" height="840" alt="image" src="https://github.com/user-attachments/assets/581f9611-5db1-48e4-94fe-0b033a413b94" /> 
<img width="385" height="840" alt="image" src="https://github.com/user-attachments/assets/853fc1d5-75df-4718-aefa-c5cc4e2ec74a" />

### Offers  

#### Implemented by Maria Alejandra Pinzon  

- **Scenario:**  
When a user opens the Offers section without an active internet connection, the app must remain functional and clearly communicate that the data displayed comes from previously stored content. Users should still be able to view offers from their recent visits even while offline, without confusion or unexpected behavior.

- **Design Solution:**  
The OffersUserView implements Eventual Connectivity through a combination of local caching and Swift concurrency for UI updates.  
When offline, the app automatically displays a  banner at the top of the screen. This banner appears only if there’s no network connection, following the principles of clarity and transparency. The offers displayed are fetched from locally cached data using the last valid session snapshot, ensuring instant load times and continuity of experience.  

- **Justification:**  
This design ensures usability, predictability, and ethical UX communication. By combining background concurrency for data grouping (GCD) and reactive state handling (Combine Multithreading), the app maintains smooth performance even in offline mode. The user stays informed about their connection status without disruptive pop ups, reinforcing trust and transparency in SUMAQ’s interface. The design prioritizes inclusivity allowing access to relevant content regardless of connectivity.


<img src="https://github.com/user-attachments/assets/22e5295c-d33a-48db-8a3b-9f93a6129316" width="400px" />


### Reviews 

#### All of the following scenarios were implemented by Rodrigo Paz

- **Scenario:** The user tries to see their past restaurant reviews while they have no internet connection.

- **Design Solution:** The review history screen first loads locally stored reviews from the device, allowing the user to immediately see previously saved content even when offline. A connectivity check runs on view load to determine network status. If offline, the screen shows a friendly message explaining the situation and keeps the cached reviews visible. When the connection returns, the view fetches updated reviews from the server in the background and refreshes the list without interrupting the user experience.

- **Justification:**  This protects usability by ensuring users always have access to their review history, regardless of connectivity. It prevents blank screens, maintains continuity, and communicates clearly why fresh data cannot be fetched. The approach follows an offline-first pattern and builds trust by showing the app continues to work reliably under poor network conditions.
<img src="https://github.com/user-attachments/assets/7c0d1d39-4da0-45d8-9bc0-1d35eb18b88d" width="385" height="840" />
<img src="https://github.com/user-attachments/assets/4bd98e3e-dfb6-48d9-8c57-f0edde116a0f" width="385" height="840" />



- **Scenario:** A user opens a restaurant’s detail page and wants to read reviews, but they temporarily lose internet or have low signal.

- **Design Solution:** The reviews tab uses its own connectivity state so only that section reacts to network status. Cached restaurant reviews are shown first, allowing instant access. If the device is offline, a helpful offline message appears and real-time updates are paused. When internet is restored, the list updates with the newest reviews without interrupting navigation in the rest of the detail view.

- **Justification:**  This approach keeps the restaurant detail page fully functional and avoids blocking menu and offer information when only reviews require internet. It improves resilience by handling each tab independently, offering a smooth experience even when signal changes mid-session. Users can still make dining decisions while being informed politely when fresh review content cannot load.

<img src="https://github.com/user-attachments/assets/26cc1ed9-ec19-4c15-963a-6a6f12125341" width="385" height="840" />
<img src="https://github.com/user-attachments/assets/bb0d5abc-1f20-41e0-948d-82f2ee1b353d" width="385" height="840" />


- **Scenario:** The user tries to write and submit a new review while offline or in a low-connectivity environment.

- **Design Solution:** Before opening the review form, the button checks internet availability. If the connection is unavailable, the app stops the action and displays a message explaining that reviews must be uploaded online. The button remains visible and styled normally, but instead of navigating it shows a friendly alert inviting the user to try again once connected.

- **Justification:**  This prevents users from entering text that cannot be submitted, avoiding lost effort and confusion. It protects data integrity by blocking unsynchronized writes and preserves trust through transparent messaging. The feature supports an offline-aware design while still making the review action discoverable and convenient once the network returns.

<img src="https://github.com/user-attachments/assets/7c5c4d53-8d5d-4733-9110-057c312cab20" width="385" height="840" />


## Restaurant Side

### Home  

#### Implemented by Maria Alejandra Pinzon  

- **Scenario:**  
When a restaurant user opens the Home screen while offline, the app must still display their menu items and essential information without causing confusion or showing blank views. The user should understand that they are viewing locally stored content and that any updates or new dishes they create will be synchronized once connectivity is restored.

- **Design Solution:**  
The RestaurantHomeView integrates Eventual Connectivity with a Local Storage Strategy using UserDefaults. When the device is offline, the app retrieves and displays cached dishes saved under the keys and values. A clear, friendly offline banner appears above the menu list with the message. This ensures the restaurant can still visualize their current dishes even without internet access. When online, the app fetches the latest menu data from Firestore and asynchronously updates the local cache using a detached background task. The system gracefully degrades and never leaves the user in an uncertain or broken state.

- **Justification:**  
This implementation guarantees that the restaurant owner’s workflow is uninterrupted regardless of connectivity. SUMAQ achieves real time resilience while maintaining ethical, transparent communication with the user, ensuring that SUMAQ’s restaurant side home view remains functional, responsive, and consistent with the broader Eventual Connectivity principles adopted throughout the app.

<img src="https://github.com/user-attachments/assets/e7e53237-d1cd-48e5-8583-16156508b996" width="400px" />



### Offers  

#### Implemented by Maria Alejandra Pinzon  

- **Scenario:**  
When a restaurant user opens the Offers tab while offline, the app must continue displaying their previously created offers without disruption. The user should immediately understand that the information being shown is stored locally.

- **Design Solution:**  
The OffersContent (RestaurantOffersView) view applies Eventual Connectivity through a combination of caching  and Swift structured concurrency.  
Each restaurant’s offers are cached per session, allowing the app to instantly render saved data even when offline. When there’s no internet connection, a friendly offline notice appears at the top of the screen with the following message. This notice clearly communicates the app’s state without interrupting workflow. The cached data is served immediately while background tasks asynchronously attempt to refresh offers when the network becomes available again. 

- **Justification:**  
This design ensures operational resilience and clarity under unreliable connectivity conditions. By combining NSCache memory efficiency with async/await for background updates, the Offers view delivers fast local access while aligning with SUMAQ’s Eventual Connectivity framework.  

<img src="https://github.com/user-attachments/assets/e28935ca-5498-4c80-a502-2eb999432a74" width="400px" />


### Reviews

#### Implemented by Rodrigo Paz

- **Scenario:** A restaurant owner wants to check customer reviews but has weak or no internet at the moment.

- **Design Solution:** The restaurant review screen loads previously stored reviews from local storage, showing feedback immediately while the app checks connectivity. If there is no connection, the UI displays a clear “no internet” message and keeps the existing data visible. When a connection becomes available, reviews are refreshed in the background and written back to local storage so future offline access is also supported.

- **Justification:**  This ensures business users can still access important customer feedback even in unstable network environments. It prevents data loss, avoids UI frustration, and maintains a professional, consistent experience. By syncing automatically when connectivity returns, the feature supports operational continuity for restaurants that may rely on university Wi-Fi or inconsistent signal.
<img src="https://github.com/user-attachments/assets/d6ff03c7-c86f-4a92-a025-57d4150b95ad" width="385" height="840" />
<img src="https://github.com/user-attachments/assets/c3ea7763-bdde-4142-8b71-da38b9dc63dd" width="385" height="840" />

# Flutter

##  User Side
### Offline Authentication (Login & Register) 

#### Implemented by:Daniela Torres 

- **Scenario:** 
The user attempts to log in or register while there is no internet connection available. 
- **Design Solution:** 
Implements a connectivity listener using connectivity_plus and internet_connection_checker in the AuthViewModel. If there's no internet detected, the app shows a persistente red banner on the screen warning that authentication via Fiebase is unavailable. Once the connections returns, the banner disappears automatically, allowing the login/register action to be retried without restarting the app. 

- **Justification:** 
This approach provides immediate user feedback and prevents unnecessary Firebase requests that would fail while maintaining a responsive and informative interface. 
- **Implemeneted view:** 
<img width="411" height="851" alt="EVC-register-user" src="https://github.com/user-attachments/assets/54189c53-8538-4f7e-8430-ddd2f08b29e4" />
<img width="407" height="843" alt="EVC- login- user" src="https://github.com/user-attachments/assets/8cb5016e-ff34-41b6-9f74-8f451ac4c52a" />


##  Restaurant Side
### Offline Authentication (Login & Register) 

#### Implemented by:Daniela Torres 
- **Scenario:** 
The restaurant user attempts to log in or register while there is no internet connection available. 
- **Design Solution:** 
Implements a connectivity listener using connectivity_plus and internet_connection_checker in the AuthViewModel. If there's no internet detected, the app shows a persistente red banner on the screen warning that authentication via Fiebase is unavailable. Once the connections returns, the banner disappears automatically, allowing the login/register action to be retried without restarting the app. 
- **Justification:** 
This approach provides immediate user feedback and prevents unnecessary Firebase requests that would fail while maintaining a responsive and informative interface. 
- **Implemeneted view:** 
<img width="402" height="856" alt="EVC-register-rest" src="https://github.com/user-attachments/assets/b8f71a9d-7916-404f-9c95-86e1a1478125" />
<img width="385" height="840" alt="EVC-login-rest" src="https://github.com/user-attachments/assets/f39e6fc3-a2fb-4a28-bc4b-b86df91c2f7d" />

Section | Strategy | Where it was used | How it was used | Purpose | Responsible
-- | -- | -- | -- | -- | --
Register (User) | Eventual Connectivity | In the User Register Form | Before sending registration data to Firestore, the app checks connectivity using _isOnline(). If the result is false, the data is saved locally in a Hive Box. When _isOnline() returns true again, the stored data is automatically uploaded to Firestore and removed from Hive. | To allow users to complete registration even without internet access and ensure data synchronization once the connection is restored. | María Alejandra Londoño
Register (Restaurant) | Eventual Connectivity | In the Restaurant Register Form | The app verifies connection status with _isOnline() before submitting the restaurant data. If offline, the data is temporarily stored in Hive and uploaded automatically when _isOnline() detects internet availability. | To ensure restaurant registration works seamlessly offline and automatically syncs when connectivity is regained. | María Alejandra Londoño
Visited Button | Eventual Connectivity | In the “Visited” button within restaurant detail pages | When a user marks a restaurant as “Visited,” the app checks _isOnline(). If offline, the action is saved in Hive. Once the app detects connectivity, it syncs the pending “Visited” actions with Firestore and clears the local data. | To let users mark restaurants as “Visited” even without internet, ensuring consistent synchronization later. | María Alejandra Londoño
Favorite Button | Eventual Connectivity | In the “Favorite” button within restaurant detail pages | The app uses _isOnline() to check connection before updating Firestore. If offline, the favorite/unfavorite action is stored locally in Hive. When _isOnline() returns true, the pending actions are synchronized with Firestore. | To provide a smooth user experience when adding or removing favorites offline, syncing automatically once connectivity is available. | María Alejandra Londoño

##Evidences

![WhatsApp Image 2025-10-31 at 6 52 50 PM (1)](https://github.com/user-attachments/assets/4824db39-3cf6-4dd8-921e-74d9374e5202)

![WhatsApp Image 2025-10-31 at 6 52 50 PM](https://github.com/user-attachments/assets/14f2c137-b584-4c63-9d87-1e935c46fee1)

![WhatsApp Image 2025-10-31 at 6 52 49 PM](https://github.com/user-attachments/assets/b9a9fd2f-60f7-45c5-a7af-84f4bcb6ce1c)

| Section | Strategy | Used for | Implementation | Benefit | Responsible |
|----------|-----------|----------|----------------|----------|--------------|
| Home | Eventual Connectivity | Detects network status and ensures cached restaurant data is displayed when offline. | Implemented through the `_isOnline()` function using the `connectivity_plus` package. When the device goes offline, an alert dialog shows “No Internet Connection – Cached restaurants will be displayed until the connection is restored.” Data is loaded from local cache until connectivity returns. | <ul><li>Ensures continuous user access to restaurant information even without internet.</li><li>Provides a clear visual alert about offline status.</li><li>Improves user experience by automatically recovering from connectivity loss.</li></ul> | Angélica Ortiz |
| Favorites | Eventual Connectivity | Maintains access to the user's favorite restaurants while offline. | When `_isOnline()` returns false, a modal displays “Offline Mode – Favorites will still be shown using cached data.” Favorites are loaded from the local database instead of Firestore until the connection is reestablished. | <ul><li>Guarantees offline access to saved favorites.</li><li>Reduces Firestore reads by prioritizing cached data.</li><li>Seamless transition between offline and online states.</li></ul> | Angélica Ortiz |
| Offers | Eventual Connectivity | Provides offline visibility of cached promotional offers. | Uses the same connectivity check logic with a dialog message “Offers Unavailable (Offline) – Only cached offers will be visible until the connection is restored.” Cached offers are shown while awaiting reconnection. | <ul><li>Allows users to browse previously loaded offers without interruption.</li><li>Improves reliability and usability under poor network conditions.</li><li>Ensures consistency across Home, Favorites, and Offers modules.</li></ul> | Angélica Ortiz |

###Evidences
![WhatsApp Image 2025-10-31 at 7 09 12 PM](https://github.com/user-attachments/assets/37d8ddf6-a843-45d0-8eb7-9933e4604f86)

![WhatsApp Image 2025-10-31 at 7 09 11 PM (1)](https://github.com/user-attachments/assets/0a7c72ac-0762-402b-bafa-7d65e13a4c28)

![WhatsApp Image 2025-10-31 at 7 09 11 PM](https://github.com/user-attachments/assets/0dd45056-13b8-4217-894a-cbcb58dc9822)

---

# Local Storage Strategies
# Swift 

##  User Side

Section | Strategy | where it was used | How it was used | Purpose | Responsible
-- | -- | -- | -- | -- | --
Favorites | BD Local Relaciona | UsersRepository.swift | The repository now integrates Firestore (remote) with SQLite (local) through LocalStore.shared.favorites. When the user opens Favorites, the app first retrieves data instantly from SQLite to populate the UI without delay. In the background, a detached asynchronous task fetches the updated list from Firestore using async/await, then parses and sorts the results with GCD on a global queue to avoid blocking the main thread. The refreshed favorites are written back into SQLite, and a .userFavoritesDidChange notification triggers UI updates. If no connection is available, the cached data remains visible with no errors, ensuring full offline access. | To implement a smooth, responsive offline-first experience where Favorites data is always available, updated automatically when connectivity resumes, and processed efficiently through multithreading (GCD + async/await). | Gabriela Escobar
Review History | Relational DB | SUMAQ/storage/Database.swift, SUMAQ/storage/Store.swift, SUMAQ/storage/DAO/ReviewsDAO.swift, SUMAQ/data/repositories/ReviewsRepository.swift | Reviews are persisted in a local SQLite database (WAL + serialized access). The app reads from SQLite first to render instantly, then refreshes from Firestore in the background and updates the local table, keeping history usable offline and after restarts. | Fast offline access to reviews, fewer network calls, and a responsive UI even with poor connectivity. | Rodrigo Paz
Review Images | Local files | SUMAQ/model/ReviewImageStore.swift, SUMAQ/view/LocalFileStore.swift, SUMAQ/data/repositories/ReviewsRepository.swift | Images for the current user’s reviews are saved under Documents/my_reviews/{reviewId}.jpg. The UI checks the local path first; if missing, it downloads asynchronously and saves atomically to disk, so future loads work offline. | Enable offline viewing, speed up image rendering, and reduce bandwidth usage while limiting storage to the user’s own images for privacy. | Rodrigo Paz
Login | Keychain | SUMAQ/model/KeychainHelper.swift, SUMAQ/view/LoginView.swift | Last email and encrypted offline credentials are stored in the iOS Keychain with device-only access. If there is no internet, the app validates entered credentials against the saved record and grants limited offline access. | Preserve access without network while keeping credentials secure and non-synced across devices. | Rodrigo Paz
Home Page | Relational DB (SQLite) | SUMAQ/view/HomeUserView.swift, SUMAQ/storage/Store.swift, SUMAQ/storage/DAO/RestaurantsDAO.swift | The Home screen integrates Firestore (remote) with SQLite (local) through LocalStore.shared.restaurants. When users open Home, the app tries Firestore first.. On network failure, it reads cached restaurants from SQLite via `RestaurantsDAO.all()` and renders them, keeping Home usable offline. All UI updates happen on`MainActor for thread safety. | To implement an Home that shows restaurants even without connectivity, updates when online, and keeps write operations off the main thread. | Maria Alejandra Pinzon
Login | Keychain | SUMAQ/model/KeychainHelper.swift, SUMAQ/view/LoginView.swift | Stores the last used email address in the iOS Keychain for convenience. Each time a user logs in successfully, their email is saved using KeychainHelper.shared.saveLastLoginEmail(user). On view appear, if a saved email exists in Keychain, it automatically prefills the email field using getLastLoginEmail(), so users don't have to retype it every time. This provides a better UX while keeping credentials secure at device level. | To remember the last login email for faster subsequent logins, improving user convenience without compromising security. | Maria Alejandra Pinzon

##  Restaurant Side

Section | Strategy | where it was used | How it was used | Purpose | Responsible
-- | -- | -- | -- | -- | --
Reviews  | Relational DB | SUMAQ/storage/Database.swift, SUMAQ/storage/Store.swift, SUMAQ/storage/DAO/ReviewsDAO.swift, SUMAQ/data/repositories/ReviewsRepository.swift, SUMAQ/view/RestaurantReviewView.swift | Restaurant reviews are stored locally in SQLite (WAL + serialized access). The screen loads from SQLite first for instant rendering and works offline; when connectivity returns, it refreshes from Firestore in the background and updates the local table so the next open is fast and up to date. | Provide a smooth, offline-first experience for restaurants to read reviews even with poor or no internet, reduce network calls, and keep the UI responsive. | Rodrigo Paz
Login | Keychain | SUMAQ/model/KeychainHelper.swift, SUMAQ/view/LoginView.swift | The last email and encrypted offline credentials are saved to the iOS Keychain with device-only access. If there’s no internet, the app validates the entered credentials against the saved record and allows limited offline access to restaurant-facing views. | Ensure restaurants can access essential information without network while keeping credentials secure and not synced across devices. | Rodrigo Paz
Restaurant Menu | UserDefaults Key value | SUMAQ/view/RestaurantHomeView.swift | Dishes snapshots are cached in UserDefaults per restaurant using dishes.byRestaurant.<restaurantId> and dishes.lastSyncAt.<restaurantId>. On appear, if cached exists, it renders instantly; otherwise shows a spinner while fetching. In parallel, it always fetches fresh Firestore data; on success, it updates both the UI and UserDefaults via kvSet in Task.detached. On failure and if already cached, it keeps the local data silently; if no cache, it surfaces an error. A lightweight DishKV Codable struct maps domain Dish to UserDefaults payloads. The relativeTimeString() function displays when data was last synced. | To make the Restaurant Menu tab resilient offline by caching dish snapshots and showing them immediately without a network delay, while keeping writes off the main thread. | Maria Alejandra Pinzon


# Flutter
##  User Side
| Section| Strategy | where it was used | How it was used |Purpose|Responsible|
|-------------|------------|---------------|------------------------|------------------------|----------------|
| Reviews| Relational Local Data Base| In the Reviews section, to locally structured review data retrieved from Firestore      |Whenever the user opens the Reviews section, the most recent reviews are fetched from Firestore, they are locally in a SQLite database using structured fields such as: id, userId, restaurantId, rating, comment and timestamp.If the device is offline the apps read directly from the SQLite so the user can still view reviews without internet access. | It enables the offline reading of previously fetched reviews, to provide a structured and queryable realtional format and reduce firestore reads and improve performance.  | Daniela Torres |
|Reviews|Key/Value Data Base with Hive|It ws used in the Reviews module|Hive was used to store small metadata and configuration values, such as, the last sync timestamp, the total number of loaded reviews. This allows the app to know when to re-sync data from Firestore and display locally cached reviews while waiting for an internet connection.|This ensures efficient synchronization between local data and Firestor. In order, to maintain lightweight, fast-access key/value data for quick app responses|Daniela Torres |
|Reviews|Local Files|In the Reviews module, as temporary cache for the reviews images|When the user uploads an image in their review, the app temporarily saves the image in the local file system using the path_provider. If the user is offline, the review and its associated image path are stored locally. Once internet connectivity is restored, the app reads the stored review and image file, uploads the image to FIrebase STorage, asned the review data to Firestore and deltes the local image file once the upload is successful. |Allows users to attach images o reviews even while offline, to ensure no data loss for reviews cretaed without an internet connection. Enable automatic synchronization when connectivity returns|Daniela Torres|
|Reviews|Shared Preferences|In Review module | With SharedPreferences stores lightweight configuration and user-specific data, such as, hasReviewed_<restaurantId> flags, with preferred sorting order for reviews and last connectivity state to toggle UI indicators. |This enhances user experience by preserving app preferences and maintaining consistent behavior between sessions.The iamges are uploaded to Firebase and saved locally SQLite and Hive, the user can still write reviews and attach images and is stored locally until conncection is restored. Once the app recover connectivity, the app automatically uploads stored images to Firebase.|Daniela Torres|
Register (User) | Local Storage using Hive Box | In the User Register Form | When a user fills out the registration form, the data (such as name, email, password, and profile details) is temporarily stored in a Hive Box if there is no internet connection. Once the connection is restored, the app automatically synchronizes the stored data with Firestore and clears the Hive Box. | To ensure that user registration data is not lost when there is no internet connection, improving reliability and user experience in offline scenarios. | María Alejandra Londoño
Register (Restaurant) | Local Storage using Hive Box | In the Restaurant Register Form | The restaurant registration form stores all input fields (such as restaurant name, address, type, contact info, and owner ID) locally in a Hive Box when the internet connection is unavailable. When the device reconnects, the stored data is automatically uploaded to Firestore and removed from local storage. | To allow restaurant owners to complete the registration process even when offline, ensuring data persistence and synchronization once the internet connection is restored. | María Alejandra Londoño
Visited Button | Local Storage using Hive Box | In the “Visited” button functionality within restaurant detail pages | When a user marks a restaurant as “Visited,” the action is first saved locally in a Hive Box if there is no internet connection. Once the connection is restored, the app automatically synchronizes the pending “Visited” data with Firestore and clears it from local storage. | To ensure that users can interact with the “Visited” feature even without an internet connection, maintaining consistency and synchronizing actions once online. | María Alejandra Londoño
Favorite Button | Local Storage using Hive Box | In the “Favorite” button functionality within restaurant detail pages | When a user adds or removes a restaurant from favorites, the change is stored locally in a Hive Box if the device is offline. When connectivity returns, the app automatically updates Firestore with the correct favorite status and clears the local data. | To allow users to manage their favorite restaurants seamlessly even while offline, guaranteeing synchronization with Firestore once the connection is available. | María Alejandra Londoño
Favorites | Hive (NoSQL local storage) | Guarda y recupera los restaurantes marcados como favoritos por el usuario. | Clase HiveFavoritesCache maneja una caja (favoritesBox) que almacena una lista de mapas convertidos desde objetos Restaurant. Se usa init() para abrir la caja, cacheFavorites() para guardar los favoritos, getCachedFavorites() para leerlos y clearCache() para limpiarlos. | Permite acceso instantáneo a los favoritos sin conexión.Almacena datos estructurados de forma persistente.Optimiza el rendimiento del módulo de favoritos. | Angélica Ortiz
Restaurants | SharedPreferences (key-value storage) | Cachea temporalmente la lista completa de restaurantes y los muestra offline. | En UserHomePage, se guarda la lista serializada (cached_restaurants) usando SharedPreferences. Al iniciar la app, si no hay red, se lee el JSON almacenado y se reconstruyen los objetos Restaurant. | Permite mostrar datos previos sin conexión.Reduce consultas a Firestore.Mejora la experiencia del usuario en modo offline. | Angélica Ortiz
Offers | SQLite (relational local database) | Almacena ofertas locales creadas sin conexión y sincroniza al reconectarse. | Clase OfferDB usa sqflite para crear la tabla offers con campos restaurant_id, title, description, price, synced, etc. Métodos insertOffer(), getUnsyncedOffers() y markAsSynced() permiten CRUD y sincronización. | Soporta consistencia transaccional.Permite sincronización diferida de datos.Ideal para manejar estados offline → online. | Angélica Ortiz
Dishes | File-based JSON storage (manual persistence) | Guarda platos creados o editados sin conexión y los sincroniza luego. | Clase DishRepository usa archivos locales (local_dishes.json) en el directorio de la app (getApplicationDocumentsDirectory()). Métodos _saveDishLocally(), getLocalDishes(), syncLocalDishes() controlan el flujo offline/online. | Garantiza disponibilidad de datos cuando no hay red.Sincroniza automáticamente con Firestore al reconectarse.Evita pérdida de información en ediciones offline. | Angélica Ortiz

---
# Multi-threading Strategies
# Swift 

## User Side

Section | Strategy | Used for | Benefit | Responsible
-- | -- | -- | -- | --
Favorites list | Grand Central Dispatch (GCD) | Used to get and process the list of favorite restaurant IDs from Firestore in a background thread. Parsing and sorting operations run on a global queue to avoid blocking the main thread while preparing data for the UI. | Ensures that fetching and processing the favorites list happens smoothly without interrupting the main UI thread, improving load times and responsiveness. | Gabriela Escobar
Favorites page | Swift Concurrency (async/await) | Used to coordinate asynchronous Firestore and local SQLite reads, allowing data to load in parallel and refresh automatically when updates arrive. The view tasks are cancellable to prevent inconsistent UI states. | Provides structured, safe, and readable concurrency for async operations, allowing the page to remain fluid while synchronizing data between local and remote sources. | Gabriela Escobar
Reviews | Closures | Track image upload progress from storage and relay progress to the UI without blocking. | Real-time feedback during uploads and smoother perceived performance. | Rodrigo Paz
Reviews  | Grand Central Dispatch (GCD) | Load user info and reviews concurrently on background queues and notify the main thread when all are ready. | Shorter load times and a responsive interface by keeping heavy work off the main thread. | Rodrigo Paz
Reviews  | Swift Concurrency (async/await) with TaskGroup | Create multiple reviews in controlled parallel batches, adding tasks as others finish and handling errors per item. | Prevents network overload, speeds up batches, and improves reliability with fine-grained error handling. | Rodrigo Paz
Reviews | Combine | Stream review changes from the backend to the UI, delivering updates on the main thread and cancelling subscriptions when views disappear. | Instant updates without polling, consistent state across views, and efficient resource use. | Rodrigo Paz
| Offers page | Grand Central Dispatch (GCD) | Used to offload CPU-bound filtering and grouping operations to a background queue (QoS .userInitiated). Heavy search and grouping work executes on `filterQueue`, then results are delivered back on the main queue via `DispatchQueue.main.async`. Uses `DispatchWorkItem` to cancel in-flight computations when users keep typing. | Keeps the UI responsive during real-time search filtering. Avoids blocking the main thread with heavy filtering operations, providing smooth search experiences even with large datasets. | Maria Alejandra Pinzon |
| People Nearby | Closures | Used for Bluetooth scanning callbacks to handle device discovery events asynchronously. Closure properties (onCentralStateChange, onScanStarted, onDeviceFound, etc.) are called on the main thread with DispatchQueue.main.async to update UI state reactively when Bluetooth events occur. | Allows real time updates of nearby device counts and scanning status without blocking the Bluetooth delegate callbacks or the main UI thread. Provides smooth, responsive Bluetooth discovery experience. | Maria Alejandra Pinzon |
| Map loading | Swift Concurrency (async/await) | Uses a Throwing TaskGroup with bounded parallelism maxConcurrent = 4 to resolve multiple restaurant addresses concurrently. | Enables true parallelism devices when geocoding addresses, dramatically reducing map load times compared to sequential processing. The actor-protected cache prevents duplicate geocoding requests. | Maria Alejandra Pinzon |
| Home page | Swift Concurrency (async/await) with TaskGroup | Orchestrates initial content loading  to run three concurrent tasks: loading restaurants, initializing map via MapController, and loading new restaurant notification state. All tasks complete before committing results to view state. | Significantly reduces initial screen load time by fetching restaurant data, map annotations, and notification state in parallel instead of sequentially. Users see content much faster on app launch. | Maria Alejandra Pinzon |
| Offers page | Combine | Debounces and coalesces search input events reactively using PassthroughSubject. The Combine pipeline triggers background GCD computation only after the user pauses typing for 250ms. Cancels subscriptions when view disappears. | Reduces unnecessary filtering operations during rapid typing, saving CPU cycles and improving battery efficiency. Provides smooth, predictable search behavior with no stuttering. | Maria Alejandra Pinzon |



##  Restaurant Side


Section | Strategy | Used for | Benefit | Responsible
-- | -- | -- | -- | --
Restaurant reviews page | Grand Central Dispatch (GCD) | Load restaurant profile info and reviews concurrently on background queues, then notify the main thread to render when all tasks finish. | Faster load times and a responsive UI by keeping heavy work off the main thread. | Rodrigo Paz
Restaurant reviews | Combine| Subscribe to backend changes for this restaurant’s reviews and deliver updates on the main thread; cancel subscriptions when the view disappears. | Instant updates without polling and consistent state across sessions with efficient resource use. | Rodrigo Paz






# Flutter
##  User Side
| Section| Strategy | Used for  |Benefit |Responsible|
|-------------|------------|---------------|------------------------|----------------|
| Home-Loyalty Rate|Future | Used in the UserLoyaltyRankingPage to asynchronously fetch the loyalty rates of restaurants via visitVM.getWeeklyLoyaltyRates() before rendering.   | Prevents the UI from freezing while data is fetched; allows showing a loading indicator and then updating once data arrives.| Daniela Torres |
| Home-Loyalty Rate|Future con Handler | Used in the onTap() of each restaurant card in UserLoyaltyRankingPage, where .then() handles the Firestore fetch (FirebaseFirestore.instance.collection("Restaurants").doc(...).get().then(...)). | Runs Firestore queries in the background and executes UI navigation to the detail page, only when data retrieval is complete it keeps interactions smooth and responsive.| Daniela Torres |
| Home-Loyalty Rate|Future con handler + Future con async/await |Used in the PopularityViewModel and VisitViewModel, combining async/await for network calls with .then() handlers for UI transitions. For example: calculating weekly popularity (await _visitsRepository.getWeeklyVisitCounts()) and then updating the Provider state. |Allows chaining background operations while maintaining readable asynchronous code. It prevents from blocking the UI and ensures sequential logic such as (data → computation → UI update). | Daniela Torres |
| Home-Loyalty Rate|Stream |Used in UserLoyaltyRankingPage via StreamBuilder<QuerySnapshot> to listen in real time to the Restaurants Firestore collection. |Enables live updates of restaurant data, names, ratings, etc. without reloading or refreshing the screen which is perfect for real-time loyalty rankings. | Daniela Torres |
| Home-Loyalty Rate|Isolates|Used conceptually through Flutter’s concurrency model when computing loyalty and popularity data (inside getWeeklyLoyaltyRates() and calculateWeeklyPopularity()), which runs heavy data aggregation off the UI thread. |Distributes work across background isolates to avoid blocking animations and user interactions, improving app performance on lower-end devices. | Daniela Torres |
Restaurant-Home | Future | Used to asynchronously fetch restaurant-related data such as weekly visit counts or dish information through FutureBuilder, for example: FutureBuilder<Map<String, int>>(future: visitVM.getWeeklyVisitCounts(), ...). | Prevents UI blocking while data loads.Allows showing placeholders or progress indicators until data arrives.Improves responsiveness by handling asynchronous Firestore or computation tasks efficiently. | María Alejandra Londoño
Restaurant-Home | Future with Handler (then, catchError) | Used inside the Connectivity listener to handle synchronization of local data with Firestore. Example: dishRepository.syncLocalDishes().then((_) {...}).catchError((e) {...}); | Runs Firestore sync operations in the background.Allows explicit success/error handling (e.g., showing SnackBars on success or failure).Keeps UI smooth while ensuring background synchronization reliability. | María Alejandra Londoño
Restaurant-Home | Future with async/await | Used to simplify asynchronous logic when waiting for local-to-remote data sync operations, such as: await dishRepository.syncLocalDishes();. | Makes asynchronous code cleaner and easier to read.Ensures sequential execution (e.g., wait for sync → then show confirmation).Prevents UI freezing while maintaining logical order of operations. | María Alejandra Londoño
Restaurant-Home | Stream | Used via StreamBuilder<DocumentSnapshot> to listen in real time to Firestore document changes: FirebaseFirestore.instance.collection('Restaurants').doc(restaurantId).snapshots(). | Enables real-time UI updates when restaurant data changes in Firestore.Removes the need for manual refreshes or repeated fetch calls.Improves reactivity and keeps data synchronized automatically. | María Alejandra Londoño
| Multithreading (Compute / Isolates) | Offload CPU-bound work to background isolates | Calculate heavy statistics (e.g., favorite stats) without blocking the UI: `compute(calculateFavoriteStats, vm.favorites)` | Uses `compute()` (Flutter's helper for isolates) to run `calculateFavoriteStats` in a background isolate. The main thread sends the favorites list and receives aggregated results when finished. | Angélica Ortiz |
| Multithreading (Async I/O with Futures & async/await) | Run network, DB, and file I/O off the UI thread | Fetching restaurants, reading/writing SharedPreferences, SQLite operations, file JSON read/write, and Firestore calls (`vm.fetchRestaurants()`, `OfferDB`, `DishRepository`) | All I/O operations are implemented as `Future`s and awaited with `async/await` or handled with `.then()`. Examples: `Future.microtask(() async { ... await vm.fetchRestaurants(); ... })`, DB access `await OfferDB().insertOffer(...)`, and file writes in `DishRepository._saveDishLocally()`. | Angélica Ortiz |
| Multithreading (Background synchronization tasks) | Perform long-running syncs (local→Firestore, uploads) in background flows | Synchronize local dishes, offers, and favorites when connectivity is available (`syncLocalDishes`, `markAsSynced`, `_uploadImage`) | Sync functions first check connectivity (`_isOnline()`), then iterate local records and perform network operations asynchronously using `await`. Triggered by connectivity listeners or manual sync. | Angélica Ortiz |
| Multithreading (Stream listeners and event-driven callbacks) | Keep UI reactive while receiving data updates | Listeners for connectivity (`Connectivity().onConnectivityChanged.listen(...)`) and Firestore favorites (`getFavoriteRestaurantsStream(...).listen(...)`) | Listeners receive events and execute async handlers that update state, write to caches (Hive / SharedPreferences / SQLite), and trigger syncs. Handlers use `async/await` and `.then()` for non-blocking updates. | Angélica Ortiz |
| Multithreading (Geocoding & batch tasks) | Offload potentially slow tasks like geocoding and bulk coordinate resolution | `_loadRestaurantLocations(vm)` uses `locationFromAddress(...)` repeatedly to convert addresses into coordinates | Executed inside a `Future` (called from `Future.microtask`) that processes each address with `await` in sequence; could be adapted to `compute()` for heavier workloads. | Angélica Ortiz |
| Multithreading (Scheduled short tasks) | Schedule small background tasks without blocking the immediate UI | `Future.delayed(const Duration(seconds: 10), () { ... visitVM.loadDaysSinceLastVisitGlobal().then(...); });` for delayed dialog display | The task is scheduled post-initialization and uses the `.then()` form of `Future` to handle results asynchronously. | Angélica Ortiz |



---

# Caching Strategies
# Swift 

## User and Restaurant Side

Section | Strategy | Used for | Implementation | Benefit | Responsible
-- | -- | -- | -- | -- | --
Dishes card's images | LRU (Least Recently Used) | Used to cache and quickly retrieve dish images displayed in the restaurant dishes view. | Implemented through a custom LRUCache<Key, Value> structure wrapped by ImageCache, which stores recently loaded UIImage objects in memory. When a new image is fetched, it’s downsampled for optimal memory use and inserted with a cost parameter. If the cache exceeds its size or memory limit, the least recently used images are automatically evicted. The RemoteImage view checks the cache first before downloading any image, ensuring synchronous retrieval for already cached assets. | Significantly improves image loading performance, reduces redundant network requests, and optimizes memory usage, allowing smooth scrolling and instant display of recently viewed dishes even when offline. | Gabriela Escobar
Offers card's images | LRU (Least Recently Used) | Used to cache and quickly retrieve images shown in the offers/promotions feed and cards. | Uses the same custom LRUCache wrapped by ImageCache. Offer images are downsampled (max dimension) before insertion and stored with cost. On access, RemoteImage resolves from memory first; on miss, it downloads once, inserts, and serves subsequent hits from cache. Eviction removes the least recently used offer creatives when limits are reached. | Faster loading of recurring offer creatives, smoother scrolling during peak hours, and lower bandwidth usage as popular promotions are served from memory. | Rodrigo Paz
Reviews (author info) | NSCache | Cache basic user data (display name and avatar URL) reused across review lists and detail views. | Backed by NSCache<NSString, Wrapper> with count and total-cost limits. Views check cache first to render names/avatars immediately; a background fetch refreshes stale entries and repopulates the cache. iOS automatically evicts under memory pressure. | Instant UI for repeated authors, fewer duplicate network calls, and smoother lists with many reviews from the same users. | Rodrigo Paz
Restaurant card's images | LRU (Least Recently Used) | Used to cache and quickly retrieve restaurant images displayed in restaurant cards throughout the app (home, favorite). | Implemensted through a custom LRUCache wrapped by ImageCache.shared, which stores recently loaded UIImage objects in memory with countLimit=300 and costLimit=64MB. RemoteImage checks ImageCache first for synchronous retrieval. On cache miss, it downloads via URLSession, downsamples the image to max 900px via CGImageSource, then inserts with a cost parameter. If cache exceeds limits, least recently used images are evicted. | Significantly improves scrolling performance on restaurant lists, reduces network traffic for repeated views, and optimizes memory usage by downsampling large images. Provides instant display of recently viewed restaurant photos. | Maria Alejandra Pinzon
Restaurant offers | NSCache | Used to cache restaurant offers list per restaurantId to avoid re fetching offers when navigating back to the offers tab. | Implemented through a static NSCache<NSString, NSArray> in OffersContent view with a key equal to restaurantId. On load(), it first checks cache and serves data instantly if it is available. Then always fetches fresh Firestore data in a background Task.detached to keep data current. On successful fetch, updates both UI and cache. On reload(), it invalidates the cache to ensure new offers appear immediately. Cache eviction handled automatically by iOS under memory pressure. | Eliminates redundant network requests when switching tabs, provides instant rendering of offers, and keeps data fresh with background refresh while showing cached content immediately. | Maria Alejandra Pinzon

# Flutter
##  User Side

| Section| Strategy | Used for| Implementation |Benefit |Responsible|
|-------------|------------|---------------|--------------|------------------------|----------------|
| Home-Review|CachedNetworkImage| Efficient image caching for user profile pictures and review photos inside UserReviewHistoryPage. |Each review image is rendered using: dart CachedNetworkImage(imageUrl: review.imageUrl!) This library automatically stores downloaded images in both memory and disk cache. When the same image URL is requested again, it is retrieved instantly from the local cache instead of performing another network call.  | <ul><li>Improves scrolling and UI responsiveness.</li><li>Reduces bandwidth consumption and Firebase Storage requests.</li><li>Allows images to persist temporarily when offline (eventual connectivity support).</li></ul>| Daniela Torres |
| Home-Review|LRU Cache| Custom in-memory data caching for review objects inside UserReviewHistoryPage, implemented via ReviewCache(capacity: 50).|Structure: The ReviewCache uses a Least Recently Used (LRU) algorithm implemented through a LinkedHashMap that maintains access order. If capacity is reached, the least recently accessed one is removed. | Prevents repeated Firestore reads for recently viewed reviews.It improves performance by keeping hot data in memory.Also optimizes memory use through automatic eviction of stale entries. Finally, LRU was chosen over a simple Map because it automatically handles data eviction and keeps access time complexity at O(1)| Daniela Torres |
Restaurant-Detail | CachedNetworkImage | Efficient image caching for restaurant photos inside the Restaurant Detail Card. | Each restaurant image is rendered using a ClipRRect widget with a rounded border and CachedNetworkImage. If the imageUrl starts with 'data:image', it decodes the Base64 image; otherwise, it loads from the network and caches it automatically in memory and disk. The widget also includes placeholders and error handling for better UX. | Reduces repeated image downloads from Firebase Storage.Improves scrolling performance and loading times in the restaurant list.Ensures images persist locally for offline display (eventual connectivity support).Provides fallback and placeholder for missing or failed images. | María Alejandra Londoño
Restaurant-Reviews | In-memory Cache | Temporary storage of restaurant review objects in memory to improve response time when loading reviews in the restaurant detail section. | Implemented through a custom in-memory structure (ReviewCache) that stores a limited number of recently accessed reviews. When the cache reaches its limit, older entries are automatically replaced to maintain efficiency. This avoids repeated Firestore queries for reviews that were recently displayed. | Minimizes Firestore reads for recently viewed reviews.Improves performance and responsiveness when navigating between restaurants.Optimizes memory usage by replacing outdated entries automatically.Provides a smoother user experience with quicker review loading times. | María Alejandra Londoño
| User-Offers | Data Cache (LRU-based OfferCache) | Temporarily stores offer objects locally to avoid repeated Firestore reads. | The `OfferCache` singleton uses an internal `LruCache<String, Offer>` with a capacity of 20. When an offer is fetched from Firestore, it is stored locally. If it already exists in cache, it is retrieved instantly without another network request. | <ul><li>Reduces Firestore access frequency.</li><li>Improves performance when browsing offers.</li><li>Provides quick data retrieval and supports limited offline access.</li></ul> | Angélica Ortiz |
| RestaurantCache | Data Cache (LRU-based RestaurantCache) | Caches restaurant objects to optimize performance and reduce repeated queries. | The `RestaurantCache` static class leverages an `LruCache<String, Restaurant>` with capacity 20. Each restaurant fetched from Firestore is cached locally for instant reuse during navigation or UI rebuilds. | <ul><li>Decreases redundant network requests.</li><li>Enhances UI responsiveness in restaurant-related sections.</li><li>Efficiently manages memory through automatic eviction of old entries.</li></ul> | Angélica Ortiz |
| User-Offers | CachedNetworkImage | Efficiently caching promotional offer images for fast and offline display. | Each offer image in *UserOffersPage* is rendered with `CachedNetworkImage(imageUrl: offer.image!)`. Images are automatically stored in memory and disk cache, reloaded instantly when revisited, and shown even during offline sessions. | <ul><li>Optimizes performance and scrolling speed.</li><li>Reduces bandwidth consumption and Firebase Storage calls.</li><li>Ensures previously loaded images remain visible when offline.</li></ul> | Angélica Ortiz |
| Restaurant | CachedNetworkImage | Local caching of restaurant images to improve loading speed and offline access. | The restaurant image is rendered via `CachedNetworkImage(imageUrl: restaurant.imageUrl)` with placeholder and fallback asset (`default.png`). The cache system stores images in memory and disk for smooth UI rendering and offline persistence. | <ul><li>Minimizes redundant network requests for restaurant images.</li><li>Improves rendering speed and app fluidity.</li><li>Supports temporary offline image viewing.</li></ul> | Angélica Ortiz |

# Video
https://youtu.be/eYmy9ofzTVc?si=v-u1uaySpCGRE1-O