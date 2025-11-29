#  Value Proposition

## Implemented Features 

---


###  User Side

### Authentication & Session
- **Login / Register:**  
  Users can register or log in using Firebase Authentication.  
  The session persists across views (Singleton pattern).  
- **User Settings:**  
  Users can edit their profile information.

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
- **Restaurant Settings:**  
  Restaurant owners (or admin users) can edit restaurant data (description, photos, menu, hours).
- **Meal Time Notification (Type 2):**  
  Shows alert at top of home screen (Breakfast / Lunch / Dinner) according to user’s local hour.

### Section 2 – Favorites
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

### Section 4 – Reviews
- **User Reviews List:**  
  Displays all reviews written by the current user.  
  Auto-refreshes when a new review is created (Observer pattern).  
- **Image Uploads (Sensor / External Service):**  
  Each review may include an image uploaded to Firebase Storage.
- **Edit Review:**  
  Users can modify text, rating, and attached images from an existing review.

---

###  Restaurant Side

### Authentication & Session
- **Login / Register for Restaurants:**  
  Restaurants authenticate via Firebase Auth; session persists.
- **Restaurant Settings:**  
  Restaurants can edit their profile information.

### Section 1 – Menu
- **Add New Dish:**  
  Form to create and upload a new dish.  
  Once created, the dish appears in the restaurant’s own menu list.
- **View Menu:**  
  Displays all dishes belonging to the logged-in restaurant.

### Section 2 – Offers
- **Create Offer:**  
  Button to create a new offer.  
- **View Offers:**  
  Displays all offers created by the restaurant.  
  Updates dynamically after each addition.

### Section 3 – Reviews
- **Restaurant Reviews View:**  
  Shows all reviews made by users for this restaurant.

The value proposition of SUMAQ is grounded in offering a seamless, context-aware dining discovery experience that benefits both users and restaurants through real-time information, personalization, and direct interaction. For users, the app integrates essential features such as GPS-based map navigation, occupancy estimation via Bluetooth, personalized review creation and editing, a dynamic favorites system, and time based recommendations, creating a smart, adaptive guide for choosing where to eat. The inclusion of User Settings further enhances autonomy and personalization. At the same time, restaurants gain value through tools that allow them to manage their digital presence directly, including editable profiles, menu creation, offer management, and access to user-generated reviews. These implemented features collectively strengthen SUMAQ’s value proposition by streamlining decision-making for diners, empowering restaurants near to Universidad de los Andes to stay competitive and visible, and fostering a transparent, data-driven ecosystem that benefits both sides of the platform.


## Business Questions

### Swift
- **What is the average amount of time that users spend in the app per session?**  
This is a Type 1 question because it relies on telemetry events (session_start, user_engagement) to monitor app performance and user behavior. It was implemented to measure engagement depth, detect friction, and evaluate how UX or release changes affect user interaction. The answer is that users spend on average ~13 minutes and 18 seconds per session, with about 1.9 sessions per user, indicating healthy engagement.

- **Which parts of the app do users spend the most time on?**  
This is a Type 5 question because it combines telemetry (Type 1) with feature evaluation (Type 3), helping understand both behavior and product value. It was implemented to identify the most visited screens and validate which sections users find most useful.  The answer is that the Home screen concentrates the most engagement, with users spending about 32 total minutes (~5 minutes per session) exploring restaurants and content there.

- **Do users spend more time in certain parts of the app?**  
This is a Type 5 question because it compares engagement across app sections, merging performance data with UX insights. It was implemented to confirm navigation patterns, detect friction in less-used sections, and prioritize UI improvements. The answer is that the Home screen overwhelmingly dominates user attention, making it the main hub for interaction and exploration.

- **What percentage of users who write a review also upload a photo?**  
This is a **Type 3** question because it evaluates the quality of a core feature (reviews) and informs potential UI/UX improvements. It was implemented to assess review completeness, validate the storage of imageURL in Firestore, and detect opportunities to encourage richer content. The answer is that **34.92% of reviews contain a photo**, meaning roughly **1 in 3** users upload an image along with their review.

- **Which restaurants have been added to favorites the most?**  
This is a Type 4 question because it extracts business value from user behavior data and can guide strategic partnerships. It was implemented to identify highly favored restaurants and uncover opportunities for promotions, loyalty programs, or featured placement. The answer is that Wingstop, Crepes & Waffles, and Villa Paulina are the top three restaurants most added to favorites, showing strong user preference and commercial potential.

- **What is the average number of different restaurants explored per user during a Home session?**  
This is a Type 5 question because it mixes telemetry (Type 1) with feature-performance evaluation (Type 3). It was implemented to verify whether the Home screen successfully drives exploration and to measure how interface changes impact browsing depth. The answer is that users explore slightly more than 2 unique restaurants per session, showing moderate exploration and providing a baseline to evaluate future improvements.


### Flutter
**Sprint 4**
- **Which restaurants receive highest average satisfaction scores based on reviews**  
This is a Type 5 question because it combines user-generated review telemetry (Type 1) with an analytic evaluation of a feature’s impact on satisfaction patterns (Type 3). It was implemented to understand whether the review system effectively captures meaningful user sentiment and whether the “Top Rated Restaurants” feature accurately reflects community preferences.The answer is that the highest average satisfaction scores are concentrated in a small subset of restaurants, showing that users consistently reward strong service and food quality. This provides a reliable baseline to measure how future interface improvements, such as enhanced review flows or rating prompts, may influence rating distribution and user engagement.
- **Which restaurant categories (e.g., fast food, desserts, seafood) generate the most Favorites additions?**
This is a Type 4 question because it focuses on using app data to understand user preferences and behavior, which can help the business optimize offerings or marketing strategies. Specifically, it aims to identify which restaurant categories (e.g., fast food, desserts, seafood) are most frequently added to Favorites. The answer provides insights into user demand patterns, allowing the business to make data-driven decisions to increase engagement, promotions, or partnerships with popular restaurant categories.

- **Is interaction with the Bluetooth feature associated with higher conversion to the Visited button within the same session, or with higher screen abandonment?**
Type: 3
This analysis examines whether interacting with the Bluetooth feature increases the likelihood of users clicking the Visited button during the same session, or if it instead introduces friction that causes users to leave the screen before completing the action.
Understanding this relationship helps evaluate both the effectiveness and usability of the Bluetooth feature. It also allows us to identify whether UX or feedback adjustments are needed to improve the user flow.
The analysis was conducted in Google Analytics 4 using a Conversion Funnel.

**Sprint 3**

- **Which restaurants have the highest loyalty rate, measured by repeat visits within a week?**
This question is a type 4 because it aims to measure customer loyalty by identifying which restaurants receive the most repeat visits from the same users within a one-week period. A higher loyalty rate indicates strong customer satisfaction, good service quality, and affective retention strategies. This insight helps determine which retaurants sucessfully build recurring engagement and can guide others in improving their customer experience.
- **What percentage of users who add a restaurant to favorites later remove it within the same week?**
This question is type 3 because it analyzes user engagement and retention with the “favorite restaurant” feature in the app.
By tracking both "add" and "remove" actions from the favorite_restaurant event in Firebase Analytics (exported to BigQuery), we can calculate what percentage of users remove a restaurant from their favorites within 7 days of adding it.
- **Is interaction with the Bluetooth associated with higher conversion to Visited button within the same session, or with higher screen abandonment?**
This question is a type 3 because this analysis explores whether interacting with the Bluetooth feature leads to a higher probability of pressing the Visited button within the same session, or if it instead causes users to abandon the screen.

**Sprint 2**

- **How many devices have granted location access to the app?**
This question is a type 1 beceause it measures the adoption of critical permissions (location), which are necessary to enable key features like proximity to restaurants and maps. A low percentage may indicate privacy concerns or unclear value communication to users.
- **What is the relative frequency of interactions with the Offers tab compared to the Restaurant Map when users choose where to eat?**
Is a type 3 question, as it nforms whether to prioritize improvements in the Offers tab or the Map based on where users decide most. If Offers drives more decisions, enhance deals and personalization; if Map dominates, optimize navigation and map performance.

- **Which features are students using the least in the app (e.g., Favorites, Review History, Chatbot)?**
Is a type 3 questions, because it identifies underused features that could be improved, redesigned, or removed to streamline the app and focus on high-value interactions. Understanding feature usage among students supports better alignment with their needs.


## Revenue Model
### 1. For Restaurants
- **Premium Subscriptions:**  
  Restaurants can subscribe to premium plans to access enhanced features, including:  
  - Featured placement in the app  
  - Analytics on customer behavior and engagement  

- **Featured Offers:**  
  Restaurants can pay a small fee to highlight daily menus or limited-time deals, increasing visibility among students during peak hours.  

- **Sponsored Listings & Partnerships:**  
  Restaurants and related brands can sponsor promotions or advertise within the app to boost exposure.  

- **Data Insights:**  
  Aggregated and anonymized data (from users who consent) can be sold to restaurants, helping them understand peak dining times, popular dishes, and overall trends.  

### 2. For Students (Users)
- **Rewards Program:**  
  Students earn points by trying new restaurants or leaving reviews.  
  - Points can be redeemed for discounts, sponsored by restaurants.   

## Collected Data
In this project, the application collects and stores structured user-generated and operational data across multiple Firestore collections. Each collection captures a different aspect of user behavior, restaurant characteristics, and app interactions. The main data sets usd for analysis are: 
### Collections Stored in Firestore
#### 1. Restaurants
Stores core restaurant data such as: name, imageUrl, typeOfFood, rating, address, opening_time, closing_time. This collection is used for computing rankings and determining which restaurants receive the highest average staisfaction scores. 
#### 2. Reviews
Captures user-generated feedback: comment, stars, imageUrl, userId, restaurantId, dishId, createdAtThis dataset is essential for satisfaction analysis, trends in user sentiment, and rating distribution.
#### 3. Dishes
Contains detailed information per dish, including: name, description, price, dishType, dishesTags, restaurantId, rating
#### 4. Favorites
Stores whether a restaurant or dish has been marked as a favorite by a user.
Example fields:isFavorite.This collection allows measurement of user preferences and popularity indicators.
#### 5. Offers
Stores promotional content and discounts available to users. With: title, description, discount_percentage, price, restaurant_ida, image, tags, createdAt, valid_from, valid_to. This dataset is used to evaluate user engagement with promotions and identify which restaurants or dishes respond best to discounts.
#### 6. Users
Contains user account information and basic engagement attributes: name, email, role, ownerUid, password-this represents a critical ethical and security concern, created_at. This collection provides user identity, segmentation, and loyalty insights. 
#### 7. Visits
Captures app usage signals by logging each user visit to a restaurant. It captures it with: restaurantId, userId, visitedAt. This dataset enables computation of engagement metrics such as visit frequency, session behavior, and user-restaurant interactions.

In total, the app collects data across seven Firestore collections — Restaurants, Reviews, Dishes, Users, Favorites, Offers, and Visits. These datasets capture restaurant characteristics, user feedback, dish metadata, user identity, promotional content, preference markers, and visit logs. This structured data enables us to compute restaurant satisfaction scores, evaluate user behavior, and support personalized features for engagement analytics.


# Micro-optimization strategies

## Swift

### 1. Targeted Annotation Management and Cleanup for Leak-Free Map Rendering

In the initial analysis of SUMAQ’s Home screen, Instruments showed that the most serious performance degradation came from the map-interaction layer. As the user zoomed and explored, the original implementation recreated the entire annotation set on every update, rapidly producing thousands of new annotation and tile objects. Because these objects were never released, they accumulated in memory, producing three clear leak spikes: first 4 leaked objects during login, then around 260 when the Home screen loaded, and finally a dramatic peak of 12,757 leaked instances during intensive map exploration. This pattern explains why RAM usage rose continuously instead of stabilizing and why the GPU and Core Animation were under sustained pressure whenever the user zoomed in and out of the map.

To fix this, the map view was redesigned to track the previously displayed annotations and update only those that actually changed, preventing the unnecessary creation of thousands of new objects. This selective diffing directly reduced leak generation because outdated annotations were no longer being retained off-screen. In addition, an explicit teardown step now clears all annotations, overlays, and delegate references when the view is dismantled, breaking the retain cycles that Instruments had repeatedly flagged. After implementing this micro-optimization, the leak profile changed from three spikes to a single small and stable cluster of around 40 leaks with no subsequent spikes during Home load or map exploration, confirming that the updated annotation lifecycle and cleanup logic eliminated the root cause of the memory leaks while also making the map smoother and more efficient in the first-load scenario.


Before:

<img width="800" height="100" alt="image" src="https://github.com/user-attachments/assets/79b4bc4c-5ab9-4956-960c-d90a186e1d87" />

After:

<img width="800" height="100" alt="image" src="https://github.com/user-attachments/assets/6073f6ff-3047-42ef-b7c0-041c80ee3d33" />


### 2. Explicit Cleanup of Camera and Image Picker Controllers to Eliminate Photo-Flow Memory Leaks

In this scenario, Instruments revealed that creating a review with photo capture and upload was one of the most leak-prone flows in SUMAQ. Each time the user opened the “New Review” form, invoked the camera or gallery, and confirmed an image, the Leaks instrument reported large bursts of new leaked objects: starting with smaller increases of 40 and 1 leaks early on, then jumping to 5,866 and 2,448, and finally peaking at 15,815 and 24,961 when the photo was confirmed, uploaded to Firebase Storage, and the user returned to the review list. This pattern strongly suggested that the view controllers that wrap the camera and image picker, along with their associated image-processing tasks and closures, were not being deallocated after dismissal. High-resolution image buffers, temporary preview views, and upload handlers were effectively “sticking around” in memory, so each new review with a photo kept adding more retained objects on top of the previous ones.

The micro-optimization focused on explicitly closing this lifecycle. The review form now tracks any ongoing image-processing tasks and cancels them when the view disappears, and it also clears its reference to the selected image data if the user leaves without submitting. On the UIKit side, the camera/image picker wrapper ensures that delegate references are broken when the controller is torn down, so there are no strong reference cycles between the picker, its coordinator, and the parent view. Together, these changes ensure that camera sessions, gallery controllers, image buffers, and upload-related closures are released promptly once the modal is dismissed or the flow completes. After applying this cleanup strategy, the leak profile changed dramatically: instead of the six spikes of 40, 1, 5,866, 2,448, 15,815, and 24,961 leaked objects, Instruments now shows only two small, isolated blips of around 3 and 51 leaks and no spikes at the moments where the largest bursts previously occurred. This confirms that the new lifecycle management effectively removed the root cause of the leaks, stabilizing memory usage in the review-creation flow and preventing long-term RAM growth when users repeatedly add reviews with photos.

Before:

<img width="800" height="70" alt="image" src="https://github.com/user-attachments/assets/9f7446d8-adc8-4ac8-8236-bb68ddbb919f" />


After:

<img width="800" height="70" alt="image" src="https://github.com/user-attachments/assets/a9fc5bf8-f2fb-4c31-9783-81de12831273" />


### 3. Reducing Overdraw in the New-Review Form with Opaque Backgrounds and Simplified Modals

In the scenario where the user creates a new review (typing a comment, optionally adding a photo, and submitting), the overdraw visualization originally showed the entire “New Review” screen and its “Pick image” sheet as almost solid red. This meant the form was built as a translucent modal on top of a colored background, with additional semi-transparent cards, rounded containers, and shadows for every field, image placeholder, and button. Each time the user opened the form, scrolled it, or displayed a captured/selected image, the GPU had to blend several large overlapping layers, which matched the FPS warnings we observed around review creation and photo selection.

The micro-optimization flattens this hierarchy and turns the critical surfaces into fully opaque layers. The review form now uses a solid system background for the entire screen, text fields and image containers sit on top of opaque rounded rectangles with simple borders instead of soft shadows, and the image picker sheet is presented with a solid background rather than a translucent overlay. After these changes, the blended-layers view still shows red on interactive elements, but the tone is noticeably softer and more localized instead of covering the whole viewport. It’s not a dramatic visual transformation, but it confirms that fewer pixels are composited multiple times, meaning the GPU does less blending work during review creation and image selection, reducing small frame-time spikes and contributing to smoother interaction in this flow.

Before:

<img width="400" height="800" alt="image" src="https://github.com/user-attachments/assets/8175dc9e-0f68-4439-a55b-b25b8bc88113" />

After:

<img width="400" height="800" alt="image" src="https://github.com/user-attachments/assets/c4d41464-63c8-4225-ac71-53288c99b143" />



### 4. Caching Home Map State to Reduce GPU Spikes During Fast Tab Switching

In the scenario where the user rapidly jumps between SUMAQ’s main sections (Home, Favorites, Offers, and Review) the performance traces showed that every return to the Home tab generated the tallest GPU spikes and the most frequent FPS warnings. Even when restaurant data had not changed, SwiftUI was recomposing the entire Home view, causing the map to rebuild its region, remove and re-add annotations, and recreate all restaurant cards. This meant that simply tapping back into Home from another tab was as expensive as loading it for the first time, driving GPU utilization up and briefly pushing frame rates down during each tab switch.

The micro-optimization introduces a lightweight cache for the Home map state and makes the map view smarter about when it actually needs to update. The Home view now stores the last center, span, and annotation set, and recomputes the map only when the list of restaurants truly changes (detected via a simple hash of restaurant IDs). On the UIKit side, the map wrapper compares current annotations and region against the incoming ones and skips work when they are effectively identical, avoiding unnecessary removal/re-addition of pins and region resets. Together with stable IDs for restaurant cards to prevent their full recreation, this significantly reduces the amount of GPU work triggered on each tab switch. In Instruments, returning to Home from other sections now produces smaller GPU spikes and a smoother Core Animation FPS line, confirming that the app no longer pays the cost of a full map and list re-render every time the user navigates back to the Home tab.

Before

<img width="800" height="150" alt="image" src="https://github.com/user-attachments/assets/01f48c7c-e8ca-4055-a717-b5d713324fa6" />

After

<img width="800" height="150" alt="image" src="https://github.com/user-attachments/assets/bf5f5d88-e8da-4229-9fb4-230c000acef4" />



## Flutter
### App Before Micro Optimizations
Before the applied micro optimizations the app shows a lot of JANK or slow frames, which affects the performance of the app. 

<img width="814" height="228" alt="Captura de pantalla 2025-11-27 123657" src="https://github.com/user-attachments/assets/1b343bbb-04c4-49bb-97cf-aa12bbbbb5e8" />
<img width="811" height="229" alt="Captura de pantalla 2025-11-27 123639" src="https://github.com/user-attachments/assets/d0ad87dc-8b54-4627-8c0f-7109831e7d9d" />
<img width="806" height="218" alt="Captura de pantalla 2025-11-27 123619" src="https://github.com/user-attachments/assets/bb1a118f-e73c-4248-87b3-906ca8cd3439" />
<img width="809" height="222" alt="Captura de pantalla 2025-11-27 123605" src="https://github.com/user-attachments/assets/4dd492ce-3b5a-4f1e-8a9d-f2cdea991d9e" />
<img width="804" height="221" alt="Captura de pantalla 2025-11-27 123537" src="https://github.com/user-attachments/assets/a9c94bb1-ff67-4858-b6f9-1cd9903d709a" />

### Micro-Optimizations Made
#### 1. Optimization: Avoiding multiple notifyListeners() calls
* Before:
Each update flow triggered notifyListeners() 2–3 times, causing redundant rebuilds and unnecessary UI recomposition.
<img width="520" height="456" alt="image" src="https://github.com/user-attachments/assets/532bf629-5a44-4e4b-b402-4039d9f300da" />

* After:
The logic was consolidated so that each block now triggers only one notifyListeners() call.
Micro-optimization impact:
Reduces frame workload, prevents intermediate rebuilds, and improves scroll and animation smoothness.

<img width="681" height="431" alt="image" src="https://github.com/user-attachments/assets/a57cd855-3405-4c31-9d4e-3a28f6f97a4b" />

#### 2. Optimization:Removing unused variable inside compute()
* Before:
The compute() function defined a serial variable that was never used.
This resulted in unnecessary memory allocation and an extra operation per isolate run.
<img width="674" height="216" alt="image" src="https://github.com/user-attachments/assets/bb4e3df5-60d5-4989-abf8-47a92aaef65a" />

*After: 
The unused variable was removed.
Micro-optimization impact:
Slightly decreases heap usage and avoids meaningless assignments, improving isolate efficiency.

<img width="681" height="137" alt="image" src="https://github.com/user-attachments/assets/114c13c5-d532-4f35-869c-7f9bd6317d35" />

#### 3. Optimization: Eliminating duplicated reviews[index] = Review(...) calls
*Before: 
The logic that reconstructed a Review object was duplicated in different branches.
This caused repeated object creation and higher cognitive complexity.

<img width="671" height="261" alt="image" src="https://github.com/user-attachments/assets/05aed63b-8428-41c0-99ab-3137f2bf4798" />

*After: 
A helper method was introduced to centralize Review construction, removing repeated code.
Micro-optimization impact:
Reduces CPU work, improves maintainability, and minimizes the risk of inconsistent state updates.

<img width="678" height="320" alt="image" src="https://github.com/user-attachments/assets/ad007934-502d-4136-be95-8683b9c20be5" />

#### 4. Optimization: Updating infoMessage only when it changes
*Before: 
infoMessage was assigned on every update—even if the value was identical.
This triggered unnecessary widget rebuilds and state propagation.

<img width="676" height="147" alt="image" src="https://github.com/user-attachments/assets/dc271b24-ee05-4a12-b740-6392343fb15d" />

*After: 
Updates only occur when the new message differs from the previous value.
Micro-optimization impact:
Fewer rebuilds, reduced noise in the state tree, and lower UI thread work.

<img width="503" height="185" alt="image" src="https://github.com/user-attachments/assets/b961dd1d-fa42-449a-a214-223f90513310" />

#### 5. Optimization: Canceling streams only when active
*Before: The code attempted to cancel streams even when they were not active, causing redundant operations and event noise.
<img width="677" height="150" alt="image" src="https://github.com/user-attachments/assets/fad8336c-6c1d-4031-85e9-f3b5b1249809" />

*After: 
A guard check ensures cancellation only happens when the stream is actually running.
Micro-optimization impact:
Prevents event spam and avoids useless state changes, improving responsiveness.

<img width="676" height="171" alt="image" src="https://github.com/user-attachments/assets/67e27d69-27a8-49ac-9d8f-5f690e72470f" />

After aplying these micro-optimizations: UI rebuilds count was reduced significantly,CPU load during list updates decreased, isolate usage became more efficient, app responsiveness improved, especially during rapid user interactions, and code readability and maintainability increased. All of these optimizations makes the JANK frames to lower making the application to run smoother. This can be shown on these devtools performance: 

<img width="678" height="374" alt="image" src="https://github.com/user-attachments/assets/4c544561-7304-4ca9-9e1f-9a404f593be7" />
<img width="680" height="603" alt="image" src="https://github.com/user-attachments/assets/c29d137b-1b2c-4ae7-9d4d-d566a82d2357" />
<img width="672" height="395" alt="image" src="https://github.com/user-attachments/assets/d08138ff-1c1f-4ecf-96e5-e4ffe005d25c" />
<img width="683" height="581" alt="image" src="https://github.com/user-attachments/assets/63371793-4e8c-472c-885f-426b2428f8ad" />
<img width="672" height="397" alt="image" src="https://github.com/user-attachments/assets/206e26f4-01e1-450d-8e83-6861b7c032f2" />
<img width="677" height="180" alt="image" src="https://github.com/user-attachments/assets/1f18899e-3c67-40ed-9ab4-db396c87e49d" />






# Implemented Views
## Swift
### 1. Editing user
When clicking in the user's profile picture, the new implemented view is shown. Here, the user can edit their details, such as: name, username, photo, etc.

<img src="https://github.com/user-attachments/assets/6523916e-8c82-4038-9ec5-79e85ff14e5b" width="350">
<img src="https://github.com/user-attachments/assets/7b85313e-41ba-455f-b3fe-c36552c1ab71" width="350">

### 2. Editing Restaurant 
When clicking in the restaurant's profile picture, the new implemented view is shown. Here, the user can edit their details, such as: name, address, latitude, etc.

<img src="https://github.com/user-attachments/assets/ed82e0ba-84ff-45f6-8763-5a2d10543656" width="350">
<img src="https://github.com/user-attachments/assets/7b85313e-41ba-455f-b3fe-c36552c1ab71" width="350">

### 3. Editing Review

<img src="https://github.com/user-attachments/assets/bfc6e0e0-902a-4bd9-9415-c4079186a77d" width="350">



## Flutter
### 1. Visited Restaurants History
This view allows users to see tehir visited restaurants, in order to see either which restaurnt they like the most or try new restaurants they haven't been to yet. 

<img width="397" height="841" alt="VISITED history" src="https://github.com/user-attachments/assets/05b60c6f-0dc0-476a-990e-afa3723f8702" />


# Sprint's 4 Functionalities and Design details

## a. Features List

### User side
#### 1. Edit a Review
#### 2. Edit User at settings screen

### Restaurant side
#### 3. Edit Restaurant at settings screen

## b. Business Questions

### Swift

#### BQ1: Which restaurants receive the highest number of repeat reviews from the same users?
Type: Type 3 – Features Analysis

This question identifies restaurants where users leave multiple reviews over time. A high number of repeat reviews from the same users can indicate strong loyalty (users keep going back and updating their opinion) or persistent problems (users complain repeatedly). Understanding which restaurants generate the most repeat reviews helps SUMAQ decide whether to: (i) highlight these restaurants as “frequently reviewed” in the UI, (ii) provide restaurant owners with detailed feedback dashboards, or (iii) adjust how and when the app prompts users to submit additional reviews. For this process, we selected the top 5 restaurants that show the highest number of repeated reviews and analyzed their review patterns.
### Results:
<img width="653" height="444" alt="image" src="https://github.com/user-attachments/assets/2f5b3e95-047f-4d37-9d73-7b3b2e2281fb" />
<img width="1530" height="160" alt="image" src="https://github.com/user-attachments/assets/dc8dd69c-4e63-4d50-af69-b14625726e74" />

### Analysis:

The results show a clear pattern across the most frequently re-reviewed restaurants. Tonino’s Pasta stands out significantly with 17 extra reviews, generated by 3 different users, indicating that customers repeatedly return to update their feedback. Given its moderate rating of 3, this pattern likely reflects recurring service or experience issues rather than loyalty-driven engagement.

Lucille, Villa Paulina, and La Puerta Urban Kitchen show a moderate level of repeated reviews, each accumulating between 5–6 additional reviews. These restaurants may have inconsistent service or polarized customer experiences that motivate users to update their impressions over time.

Wingstop, on the other hand, pairs strong repeated review activity (5 extra reviews) with a high rating of 5, suggesting positive loyalty: users return frequently and feel encouraged to leave updated praise.

Overall, repeated reviews help SUMAQ identify restaurants with unstable customer experiences (e.g., Tonino’s Pasta, Villa Paulina) versus those that foster positive loyalty (e.g., Wingstop). These insights can guide targeted feature improvements, owner dashboards, and smarter review-prompting strategies.

#### BQ2: Which restaurants have the highest proportion of 5 star reviews relative to total reviews?
Type: Type: 4 - Benefits from Data

To compute the percentage of 5 star reviews for each restaurant, I used the Firestore export tables in BigQuery (Reviews_raw_changelog and Restaurants_raw_latest). Because the changelog table stores every document update, the query first reconstructs the most recent state of each review using a window function with ROW_NUMBER(). Once the latest reviews were isolated, I grouped them by restaurant, counted the total number of reviews, the number of reviews with a 5 star rating, and then calculated the proportion using SAFE_DIVIDE. Finally, this result was joined with the latest Restaurants table to retrieve the restaurant names and build the ranking shown in the visualization. This ensures that each restaurant’s score reflects the current and complete data stored in Firestore.

### Results:

<img width="726" height="467" alt="image" src="https://github.com/user-attachments/assets/ed3776fa-dac1-45f1-a359-c2845f1390f9" />
<img width="712" height="249" alt="image" src="https://github.com/user-attachments/assets/a906cee5-c130-48d7-a273-0c088d5f5bde" />


### Analysis:

The results show a clear ranking of restaurants based on the share of 5 star reviews relative to their total review volume. Dunkin’ Donuts and La Puerta Urban Kitchen have the highest proportions, indicating that a very large share of the feedback they receive is extremely positive. Wingstop and Crepes & Waffles also maintain strong satisfaction profiles with more than half of their reviews rated 5 stars. Restaurants like Villa Paulina and Tonino’s Pasta show lower proportions, suggesting more mixed or inconsistent customer experiences. Importantly, this metric is not meant to compare restaurants against each other, but rather to give each restaurant insight into how often their customers reach the maximum rating based on the reviews they already have. This helps identify whether a restaurant is consistently delivering excellent experiences or whether there is room for service improvements.

#### BQ3: How many reviews does the average user write per month?
Type: Type 3 – Features Analysis

This question is classified as type 3 because it evaluates the performance and usefulness of an existing feature: the review system. Understanding how many reviews a user writes over time helps determine whether the feature encourages consistent participation, whether the interface facilitates contribution, and whether users find value in sharing their opinions. The rationale for implementing this metric is to monitor the health of user-generated content in the app, identify opportunities to improve the review flow, and support decisions on whether to introduce prompts, incentives, or interface changes that increase engagement with reviews. By analyzing the average number of reviews per user each month, the development and product teams gain a clear indicator of feature adoption and long-term user activity.

### Results:
<img width="800" height="150" alt="image" src="https://github.com/user-attachments/assets/d8bf44f4-56e4-42f6-8f88-d0fff3540370" />
<img width="450" height="400" alt="image" src="https://github.com/user-attachments/assets/6d82cc0c-6041-4b36-92a9-2521fc07a190" />

### Analysis:
The results show that users write a relatively consistent number of reviews across the analyzed months, with an average of 3.93 reviews per user in October and 3.55 in November. This produces an overall monthly average of approximately 3.74 reviews per active reviewer, which indicates a healthy level of participation in the review feature. The small decrease between months is not large enough to suggest a decline in engagement but rather reflects natural variation in usage patterns. These values suggest that users who choose to write reviews tend to contribute multiple times within a month, which is valuable for maintaining updated restaurant feedback and supporting the overall quality of user-generated content in the app. 



### Flutter
#### BQ4:Which restaurants receive highest average satisfaction scores based on reviews
Type: Type 5 
### Analysis: 
This is a Type 5 question because it combines user-generated review telemetry (Type 1) with an analytic evaluation of a feature’s impact on satisfaction patterns (Type 3). It was implemented to understand whether the review system effectively captures meaningful user sentiment and whether the “Top Rated Restaurants” feature accurately reflects community preferences.
### Results:
The results show that the highest average satisfaction scores are concentrated in a small subset of restaurants, showing that users consistently reward strong service and food quality. This provides a reliable baseline to measure how future interface improvements, such as enhanced review flows or rating prompts, may influence rating distribution and user engagement.

<img width="252" height="523" alt="BQ" src="https://github.com/user-attachments/assets/4e5ca62d-ebba-415f-b4d8-ae4206096da5" />

#### BQ5: Which restaurant categories (e.g., fast food, desserts, seafood) generate the most Favorites additions?
Type: Type 4

To determine which restaurant categories generate the most Favorites additions, we collected the interaction data from Firebase Analytics and queried it using BigQuery. The event used for this analysis was `favorite_click`, which includes parameters such as the restaurant category (`typeOfFood`) and the action performed (`added` or `removed`). Only events where the category field was not null were included to ensure valid classification.

After filtering the events and grouping them by category, I created a visualization of the total number of “added to Favorites” actions per food category. At this stage of usage, the only category with valid Favorites interactions is **Italian**, as shown in the visualization.

**Results:**

<img width="70%"  alt="Captura de pantalla 2025-11-29 a la(s) 2 40 02 a m" src="https://github.com/user-attachments/assets/428f7772-5217-4736-8540-6542ddbbae77" />

<img width="70%"  alt="Captura de pantalla 2025-11-29 a la(s) 2 41 20 a m" src="https://github.com/user-attachments/assets/ded41204-ae00-42f9-94b5-62511c4750e8" />


**Analysis:**
The initial analytics dataset indicates that the **Italian** restaurant category is currently generating all the tracked Favorites interactions — both additions and removals. While this does not yet allow a comparative ranking across multiple food categories, it reveals that Italian restaurants are leading current user engagement within the app. As the app continues to onboard more restaurants and student users interact with a wider variety of categories, this analysis will provide stronger insights into which food types drive the highest interest and affinity.

Going forward, this metric can help identify high-demand food categories and support decisions about:


#### **BQ6: Is interaction with the Bluetooth feature associated with higher conversion to the Visited button within the same session, or with higher screen abandonment?**  
**Type:** 3  

To examine whether the Bluetooth feature contributes to meaningful engagement or introduces friction in the user flow, I analyzed session-level interaction data collected through **Google Analytics 4**. The key events used in this analysis were:

- **`bluetooth_interaction`** — triggered when users engage with the Bluetooth functionality.  
- **`visited_click`** — triggered when users tap the *Visited* button.  
- **`screen_abandonment`** — inferred from users leaving the screen without completing the intended action.

The analysis focused on sessions where a Bluetooth interaction occurred and compared them to sessions without such interaction. Using a **Conversion Funnel** in GA4, I tracked the sequence: *Bluetooth Interaction → Visited Click → Screen Exit*, ensuring that only valid in-session behaviors were evaluated.

**Analysis:**  
The current dataset reflects whether users who interact with the Bluetooth feature are more likely to proceed to the *Visited* button or instead abandon the screen. While early usage limits the strength of comparative insights, this evaluation highlights how Bluetooth functionality is influencing user behavior at this stage. As the app gains more users and Bluetooth interactions increase, this analysis will provide clearer evidence on whether the feature drives engagement or contributes to drop-off within the session.


## c. Eventual Connectiviy Strategies 


### Swift
#### 1. Edit a user
The Edit User feature implements a classic Network Falling Back to Cache strategy. The flow begins by always attempting to load the latest profile data from Firebase (the network). This is the system’s primary source of truth. However, if the device is offline or the request fails, the app does not block the UI or break the experience. Instead, it immediately retrieves the older cached version stored locally in UserDefaults through the LocalProfileCache. This ensures the Profile screen always has something to display, even if the network is unavailable. The “Content Manager” role is fulfilled by the Profile ViewModel logic that decides whether to use Firebase data or cached data depending on connectivity.

When the user taps Save changes, the same strategy applies in reverse: the app first writes all updates to the local cache, guaranteeing durability even during network failures. After caching the data, the app checks for network connectivity. If internet is available, it sends the changes to Firebase Auth and Firestore (the normal path to the cloud). If internet is not available, the system follows the pattern: the network request fails, so the app falls back into cache mode, preserving the edits locally and informing the user that changes have been stored on the device and will need to be synced manually when the connection returns.

This approach creates a full eventual connectivity cycle, where the app never loses user edits and never becomes unusable offline. As long as the device retains the cached data, the user continues seeing their latest changes (even across sessions) and synchronization happens only when the network path becomes available again. 

<img src="https://github.com/user-attachments/assets/228b1703-79ed-4bc9-b70d-cc0cade81047" height="426"/>

#### 2. Edit Restaurant

The eventual connectivity strategy in Edit Restaurant implements a fully resilient editing flow that works both online and offline using SQLite as the primary layer of persistent storage. Whenever the Settings screen is opened, restaurant data is first loaded from RestaurantsDAO (SQLite), ensuring the UI is immediately populated even without internet; then, if the device is online and there are no pending local edits, the app fetches the latest version from Firestore and updates the local database. When the user taps Save changes, the app always writes the updated fields to SQLite first, guaranteeing durability and preventing data loss. After caching the changes, the system checks connectivity: if online, it synchronizes the edits to Firestore and refreshes the session; if offline, it marks shows a grey informational banner indicating that the changes were saved locally. A SettingsConnectivityMonitor (NWPathMonitor) continuously observes the network state, and when the device transitions from offline to online, the app automatically synchronizes the latest RestaurantRecord from SQLite to Firestore no user action required. With this architecture offline-first UI, durable local writes, safe fallback, and auto-sync on reconnection Edit Restaurant guarantees that profile editing remains reliable under any connectivity condition, with no risk of losing data and a seamless user experience.

<img src="https://github.com/user-attachments/assets/c229fbd5-36ee-49df-a92b-9f1b045f1b5d" height="426"/>

#### 3. Edit a Review

The Edit Review feature implements an eventual connectivity strategy with offline-first resilience. When a user attempts to edit their review, the app first performs a network connectivity check using NetworkHelper. If no internet connection is detected, the system immediately displays an informational alert preventing the edit view from opening, clearly communicating that reviews cannot be modified without network access. This ensures data integrity and prevents user frustration from unsaved changes. When connectivity is available, the functionality is back.

<img src="https://github.com/user-attachments/assets/0e306d04-2608-4165-b042-2358abbbd65c" height="426"/>




### Flutter
#### 1. Edit a Review
This feautres include Eventual Connectivity and Multithreading. 
* **Eventual Connectivity**
The key idea here is allowing the user to update a review even when offline, and then automatically synchronizing that update when connectivity is restored. This is achieved in two main parts:
First in the updateReview method , where the app first checks whether the device is online. If it’s offline, the update is saved locally using _localDB.savePendingUpdate, and the UI is updated immediately with the new review values via _updateReviewInList, providing an optimistic, real-time experience. A message is also displayed to inform the user that the review will be sent once the device is back online. This ensures that users can continue interacting with the app seamlessly, even without an internet connection, following a classic offline-first design approach.

<img width="238" height="513" alt="image" src="https://github.com/user-attachments/assets/6feab4f3-7b7e-44e4-a623-558ce8d44979" />

<img width="740" height="711" alt="image" src="https://github.com/user-attachments/assets/07ea4c35-7d4b-4b48-8214-26074d183f06" />

Then it automatically syncs on connectivity Restoration. The app subscribes to connectivity changes using a Stream<bool>. When connectivity is restored (isOnline == true), it reads any pending updates from the local database and sends each update to the backend via _repository.updateReview. Successfully synced updates are then removed from local storage. This approach ensures eventual consistency, meaning that all changes made while offline will eventually be reflected on the server once the device is back online.

<img width="793" height="604" alt="image" src="https://github.com/user-attachments/assets/37e191b3-67e9-47a0-91d6-53fa5d87b3f4" />
<img width="237" height="513" alt="image" src="https://github.com/user-attachments/assets/8d8d5e43-aa2c-49e6-b601-23ffb01f2d05" />
<img width="205" height="183" alt="image" src="https://github.com/user-attachments/assets/56eb5eb7-7b3e-4278-9a6c-054f52c477c4" />

#### 1. Edit a User

The connectivity strategy implemented in the User Edit Form ensures a fully resilient editing experience that works both online and offline using LRUCache as the primary layer of persistent storage. When the Edit Profile screen is opened, user data is first loaded from LRUCache, ensuring the UI is immediately populated even without internet. If the device is online, the app fetches the latest user data from Firestore and updates the cache.

When the user taps "Save Changes," the app always writes the updated fields to LRUCache first, guaranteeing durability and preventing data loss. After caching the changes, the system checks connectivity: if online, it synchronizes the edits to Firestore and refreshes the current session through the UserViewModel; if offline, it shows a snackbar indicating that the changes were saved locally.

A connectivity listener continuously observes the network state, and when the device transitions from offline to online, the app automatically synchronizes any pending user updates from LRUCache to Firestore without any user action required.

With this offline-first UI, durable local writes, safe fallback, and auto-sync on reconnection, the User Edit Form guarantees that profile editing remains reliable under any connectivity condition, with no risk of losing data and a seamless user experience.

<img width="40%"  alt="IMG_7666" src="https://github.com/user-attachments/assets/53cbc146-bff7-495f-86d4-7f2b9fc60550" />
<img width="40%"  alt="IMG_7668" src="https://github.com/user-attachments/assets/dba4c22b-b511-4cac-9570-68c36f852a1c" />
<img width="40%"  alt="IMG_7667" src="https://github.com/user-attachments/assets/c1d71078-115b-4c98-8ddb-f5e480951b82" />

### 2. Edit a Restaurant 
 
The update implemented in **RestaurantHomePage** introduces a seamless and resilient workflow for restaurant owners to edit their restaurant information through an offline-first and highly responsive UI.

When the Restaurant Home screen loads, the app retrieves the restaurant’s data directly from Firestore using a real-time stream. To mirror the smooth user-experience available in the User Edit flow, a new entry point to the edit form was added: the static avatar in the AppBar was replaced with an interactive **GestureDetector** that opens the `RestaurantEditForm`. This ensures that restaurant owners can access and modify their data in a consistent and intuitive way.

Although the screen relies on Firestore streams, the structure now aligns with the offline-first editing model used in the User Form. The edit button is always available, and once inside the edit form (which can be backed by caching and synchronization like the user form), changes can be saved reliably even under unstable connectivity.

The navigation to the edit interface mirrors the pattern used in the user profile flow:  
- Tapping the edit icon opens the restaurant form immediately.  
- The form receives the current restaurant model so the fields load instantly.  
- The setup is ready for the same caching, local-write safety, and auto-sync strategies used in user editing.

This change ensures that restaurant editing triggers a predictable and cohesive flow across both user and restaurant management sections, laying the foundation for full offline-first parity.



## d. Local Storage Strategies

### Swift
### Edit Restaurant

Local storage for Edit Restaurant is implemented using a lightweight SQLite layer accessed through RestaurantsDAO. The database is created and managed by the LocalDatabase class, which initializes a local SQLite file inside the app's Library directory and applies the required migrations on startup. All restaurant fields such as name, type of food, rating, address, opening time, closing time, image URL, latitude, and longitude are persisted as columns inside the restaurants table.

When the Settings screen loads, the app retrieves the current restaurant record by querying RestaurantsDAO.getMany, which returns a RestaurantRecord model populated from SQLite. This guarantees that the UI can always display data even when Firebase is unreachable. When the user edits the restaurant profile, all changes are written back into SQLite through RestaurantsDAO.upsert. This method inserts or updates the row using an ON CONFLICT(id) DO UPDATE statement, ensuring the local copy is always the latest version of the restaurant profile, regardless of network state.

The system relies on SQLite as the durable source of truth during offline periods. Because the database lives permanently inside the app sandbox, the data remains available across sessions. When connectivity returns, the app reads the most recent RestaurantRecord from SQLite and syncs it to Firestore, ensuring that the remote database eventually matches the local edits made while offline. This mechanism provides a reliable offline editing experience where no data is lost, and synchronization occurs automatically once the network is restored.

In the images, the restaurant first edits its information while online (normal mode), updating fields like name, type of food, schedule, and address. Then the device switches to airplane mode, where the app displays an offline notice and saves all changes locally using SQLite instead of sending them to Firestore. After tapping “Save changes,” the updated values remain visible because the UI now reads from local storage. Once the device goes back online, the app automatically syncs the locally stored edits to Firestore, updates the session, and reflects the new restaurant information in the home screen, showing the latest name, photo, and details exactly as the user configured them.

<img src="https://github.com/user-attachments/assets/5444c475-d2b6-4d84-a3f2-74ae5e2a2128" width="196" height="426"/>
<img src="https://github.com/user-attachments/assets/226cebfd-2159-406b-b274-6855ab0a7139" width="196" height="426"/>
<img src="https://github.com/user-attachments/assets/a32ead4f-3459-4949-9c27-215fe3bd5fad" width="196" height="426"/>
<img src="https://github.com/user-attachments/assets/76c65a6e-8b7a-46f4-ba0c-3691feb9c15f" width="196" height="426"/>

### Flutter

## e. Multi-threading Strategies



### Swift

#### 1. Edit a Review

After the user edits a review, the change is first written to the local cache on a background thread. A detached task with utility priority captures the local storage reference and performs an upsert of the updated review record. Because this work happens away from the main thread, the UI remains responsive and the user can continue interacting with the app while the local database is being updated.

<img src="https://github.com/user-attachments/assets/326730de-6500-4490-acc0-2fa094543d7c" width="800" height="150"/>

A second detached task is used to keep the local cache in sync with the backend. Inside this task, the code fetches the updated document from the remote database, builds a fresh review model from that document, and then writes it back to the local cache. This guarantees that any server-side changes (like the final image URL after an upload) are reflected locally. The whole block is wrapped in error handling so that failures in the cache write are treated as non-fatal and simply logged or ignored.

<img src="https://github.com/user-attachments/assets/ad22fb07-5031-403d-8e70-619d20e3c5d4" width="800" height="400"/>

Image cleanup is also moved off the main thread. Another background task with utility priority calls into the shared image store and deletes any obsolete image associated with the edited review. By performing file-system operations in a detached task, disk I/O does not block the main actor, which helps keep scrolling and animations smooth.

<img src="https://github.com/user-attachments/assets/2212f241-2fcf-4481-b929-ecd52fc0d66e" width="800" height="150"/>

Finally, the screen is refreshed using structured concurrency. The view model awaits a repository method that returns the latest list of reviews, which runs on a background thread. Once the data is ready, execution jumps back to the main actor to update the in-memory reviews array that drives the UI. This pattern ensures that all heavy work (network, cache, and file access) runs in parallel on background threads, while UI-visible state changes are performed safely on the main thread.

<img src="https://github.com/user-attachments/assets/7f9398ee-d887-47c3-a61c-613ddf5505e7" width="800" height="200"/>



### Flutter
#### 1. Edit a Review
* **Multithreading with Isolates**
Flutter/Dart is single-threaded, so CPU-heavy or long-running tasks can block the UI. To avoid that, the code uses isolates via compute():

<img width="626" height="62" alt="image" src="https://github.com/user-attachments/assets/64bf81cc-3f21-4069-ba72-5b0e5c2e45c5" />
<img width="456" height="122" alt="image" src="https://github.com/user-attachments/assets/b1d91da6-00f8-4203-94a8-41fc9b70e2e8" />

The compute() function runs savePendingUpdateIsolatePayload in a separate isolate, off the main thread. This prevents the UI from freezing while updates are being serialized or processed. Similarly, when loading reviews, the code uses the same approach to ensure smooth, responsive performance without blocking the main thread.

<img width="534" height="119" alt="image" src="https://github.com/user-attachments/assets/6d6c2c12-df85-4988-b0b1-c906c9ff32f4" />

Heavy JSON serialization is handled in a background isolate, ensuring that CPU-bound work does not block the main thread. Multithreading is achieved using isolates for processing-intensive tasks, while I/O operations such as local database writes and network requests remain asynchronous (async/await) and non-blocking, keeping the app responsiv

### 1. Edit a Restaurant  
* **Offline-First Architecture with Durable Local Writes**  
The restaurant edit flow follows the same offline-first model used in the User Edit Form, ensuring that restaurant owners can safely update their information even with unstable or no connectivity.

When the **Restaurant Edit Form** opens, the current restaurant data is immediately displayed because it is loaded from Firestore and, if implemented in the same way as the user flow, can be backed by an LRUCache layer for instant UI population. This guarantees that fields such as name, address, food type, opening hours, and image load instantly, without waiting for the network.

* **Local Writes First**  
When the owner taps **Save Changes**, the form first writes all updated fields—text fields, hours, role, type of food, and the updated image URL—to the local cache. This ensures that no changes are lost, even if the device goes offline during editing or saving.

If online, the app synchronizes these edits with Firestore, updating the `restaurants/{restaurantId}` document with the new values (e.g., `name`, `typeOfFood`, `opening_time`, `closing_time`, `rating`, `address`, and `imageUrl`).  
If offline, the app saves the changes locally and shows a snackbar confirming that the edits are safely stored.

* **Image Upload Resilience**  
If the owner selects a new image, the picture is uploaded to Firebase Storage.  
If the upload cannot proceed due to lost connectivity, the path to the image file can also be cached, and the upload will be retried once connectivity is restored—mirroring the robust behavior in the User Edit flow.

* **Auto-Sync on Reconnection**  
A connectivity listener observes the network state.  
When the device transitions from offline → online, pending restaurant updates in the cache are automatically pushed to Firestore. No user interaction is needed.

* **Consistent Navigation and UI Behavior**  
The RestaurantHomePage avatar was updated into a tappable widget that navigates to the `RestaurantEditForm`, just like the user profile workflow. This ensures consistency across the app:  
- Tap avatar → open edit form.  
- Form loads instantly from cached/current data.  
- Save writes locally first, syncs online when possible.

With this architecture—instant loading, durable local updates, offline fallback, and auto-sync—the Restaurant Edit Form becomes fully reliable, mirroring the robustness and UX quality of the user editing system.



## f. Caching Strategies

### Swift
#### Related feature: User profile editing and display
#### Strategy: Online-first with local cache. User profile as a key–value cache using `UserDefaults` (per-user snapshot).
#### Explanation: Every time the user edits and saves their profile, we persist a lightweight snapshot (`name`, `email`, `username`, `budget`, `diet`, `profile picture URL`) in `UserDefaults`, namespaced by `uid`. On load, the app first uses the latest data from `SessionController`/Firestore (when online) and then overlays any cached values from `UserDefaults`. If the device is offline, the screen still shows the last locally cached version and allows edits; when connectivity returns, the user can tap “Save changes” again to sync those edits to Firebase.
<summary><strong>Views</strong></summary>

<br>

<img src="https://github.com/user-attachments/assets/7195e55f-d4ec-4beb-8631-892506cd6b03" width="196" height="426"/>

**1. Review History — Before Editing**

In the first screen, the user is viewing the Review History tab. At this stage, no changes have been made to the profile yet. The top navigation bar still shows the existing profile information stored in Firebase (e.g., the name “Belly Conklin”). This represents the baseline state of the application before the user enters the profile section to make any modifications.

---

<img src="https://github.com/user-attachments/assets/0ea156b2-6ecb-401a-b4fd-2293dbf7aed9" width="196" height="426"/>

**2. Opening and Editing the Profile Screen while being Offline**

In the second screen, the user navigates to the Profile view. The app loads the current user data by first reading from Firebase via the SessionController and then applying overrides from the local cache (UserDefaults) if any exist. Then, the user begins editing the profile information. The keyboard is visible because the user is modifying the fields. These edits are local and unsaved at this stage.

---

<img src="https://github.com/user-attachments/assets/228b1703-79ed-4bc9-b70d-cc0cade81047" width="196" height="426"/>

**3. Saving While Offline**

In the third screen, the user taps “Save changes” while the device has no internet connection. The app detects the offline state and displays a red warning: “You are offline. Changes were saved locally on this device…” The profile updates are stored only in UserDefaults. Firebase is NOT updated yet.

---

<img src="https://github.com/user-attachments/assets/52a8e69e-f715-471d-bcb0-95636ab1733a" width="196" height="426"/>

**4. Saving Again With Internet (Synchronization)**

Now with connection restored, the user presses “Save changes” again. The app synchronizes all local changes with Firebase Auth + Firestore, uploads the updated picture (if any), and refreshes the SessionController. Cloud + local data are now consistent.

---

<img src="https://github.com/user-attachments/assets/2c586f5c-d199-4023-95c7-4eb7f7fc8daf" width="196" height="426"/>

**5. Review History — After Editing**

Finally, the user returns to the Review History tab. The top navigation bar shows the updated profile name and picture, proving the synchronization process worked successfully.

### Flutter
The User Edit Form uses an offline-first caching strategy with LRUCache to handle network interruptions. When the user makes changes and the device is offline, the updated user data is saved in LRUCache. This ensures that no data is lost even if the connection is lost during editing.

Once the device reconnects to the internet, the app automatically detects the restored connectivity and synchronizes any pending updates from LRUCache to Firestore. The UI is immediately updated from the cache while the sync happens in the background, providing a seamless experience without requiring additional user actions. This strategy guarantees that changes are durable, safely cached offline, and reliably synced once connectivity is restored.


<img width="40%" alt="IMG_7669" src="https://github.com/user-attachments/assets/e0128ac0-4340-4c5c-b867-88e923dffdff" />
<img width="40%" alt="IMG_7668 2" src="https://github.com/user-attachments/assets/526fb3bf-a05d-4163-8357-8d69c22a5b51" />
<img width="40%" alt="IMG_7667 2" src="https://github.com/user-attachments/assets/01020457-2ff2-44b3-8266-a8c73df59e71" />
<img width="40%" alt="IMG_7666 2" src="https://github.com/user-attachments/assets/4177b565-0ab2-418b-b023-da2691aa3156" />


# Video
https://youtu.be/JE_1hmvuLtA?si=UbNPnCeXAHWZ9sDt
