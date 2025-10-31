<h1 align="center"> Sprint 3 </h1>


<h2 align="center">Microsprints deliverables:</h2>

<p align="center">
  <a href="MS6"><img src="https://img.shields.io/badge/MS6%20-82d8d2?style=for-the-badge&logoColor=white" alt="MS6"></a>
  <a href="MS7"><img src="https://img.shields.io/badge/MS7%20-8288d8?style=for-the-badge&logoColor=white" alt="MS7"></a>
</p>

# List of implemented features

# Implemented Features

##  User Side
### Authentication & Session
- **Login / Register:**  
   When the application is offline, the user is shown a banner indicating that they are not able to register or log in using Firebase Authentication since there isn't a internet connection detected. The system implements eventual connectivity, automatically restoring functionality once the connection is re-established. 

### Section 1 – Home (Map & Restaurants)

- **Loyalty Rate of restaurants:** 
  When selected displays the loyalty rates of each restaurant ordered form highest to lowest rate. 
 

###  Section 2 – Favorites

### Section 3 – Offers

###  Section 4 – Reviews
- **Integrated offline caching:** 
  Integrates offline caching for previously viewed reviews, which sync automatically once the connection is restored.

- **Employs an LRU cache:**
   Employs a LRU cache for improved performance and reduced data consumption 

- **Employs an image caching:**
   Integrates an image caching for pictures taken or selected for a review.  

##  Restaurant Side
- **Login / Register:**  
    When the application is offline, the user is shown a banner indicating that they are not able to register or log in using Firebase Authentication since there isn't a internet connection detected. The system implements eventual connectivity, automatically restoring functionality once the connection is re-established. 

### Section 1 – Menu

- **Loyalty Rate of restaurants:** 
  Integrates a banner that shows the loyalty rate of the users. 

###  Section 2 – Offers

### Section 3 – Reviews



---
# Business Questions

## Swift

# BQ 1: What percentage of users who write a review also upload a photo along with it?

**Type:** 3

**Rationale:**

**Implementation:**
 ### Results


# BQ 2: Which restaurants have been added to favorites the most across all users, indicating higher popularity and potential business value?

**Type:** 4

**Rationale:**

**Implementation:**


 ### Results

# BQ 3: What is the average number of different restaurants explored per using during a single session at home screen?

**Type:** Mixed (Type 1 and Type 3) 

**Rationale:**

**Implementation:**

 ### Results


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

**Implementation:**


 ### Results

# BQ 6: Is interaction with the Bluetooth associated with higher conversion to Visited button within the same session, or with higher screen abandonment. 

**Type:** 3

**Rationale:**

**Implementation:**


 ### Results



---


# Eventual Connectivity Strategies

# Swift 

##  User Side

##  Restaurant Side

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

---

# Local Storage Strategies
# Swift 

##  User Side



##  Restaurant Side

# Flutter
##  User Side
| Section| Strategy | where it was used | How it was used |Purpose|Responsible|
|-------------|------------|---------------|------------------------|------------------------|----------------|
| Reviews| Relational Local Data Base| In the Reviews section, to locally structured review data retrieved from Firestore      |Whenever the user opens the Reviews section, the most recent reviews are fetched from Firestore, they are locally in a SQLite database using structured fields such as: id, userId, restaurantId, rating, comment and timestamp.If the device is offline the apps read directly from the SQLite so the user can still view reviews without internet access. | It enables the offline reading of previously fetched reviews, to provide a structured and queryable realtional format and reduce firestore reads and improve performance.  | Daniela Torres |
|Reviews|Key/Value Data Base with Hive|It ws used in the Reviews module|Hive was used to store small metadata and configuration values, such as, the last sync timestamp, the total number of loaded reviews. This allows the app to know when to re-sync data from Firestore and display locally cached reviews while waiting for an internet connection.|This ensures efficient synchronization between local data and Firestor. In order, to maintain lightweight, fast-access key/value data for quick app responses|Daniela Torres |
|Reviews|Local Files|In the Reviews module, as temporary cache for the reviews images|When the user uploads an image in their review, the app temporarily saves the image in the local file system using the path_provider. If the user is offline, the review and its associated image path are stored locally. Once internet connectivity is restored, the app reads the stored review and image file, uploads the image to FIrebase STorage, asned the review data to Firestore and deltes the local image file once the upload is successful. |Allows users to attach images o reviews even while offline, to ensure no data loss for reviews cretaed without an internet connection. Enable automatic synchronization when connectivity returns|Daniela Torres|
|Reviews|Shared Preferences|In Review module | With SharedPreferences stores lightweight configuration and user-specific data, such as, hasReviewed_<restaurantId> flags, with preferred sorting order for reviews and last connectivity state to toggle UI indicators. |This enhances user experience by preserving app preferences and maintaining consistent behavior between sessions.The iamges are uploaded to Firebase and saved locally SQLite and Hive, the user can still write reviews and attach images and is stored locally until conncection is restored. Once the app recover connectivity, the app automatically uploads stored images to Firebase.|Daniela Torres|
##  Restaurant Side



---
# Multi-threading Strategies
# Swift 

##  User Side



##  Restaurant Side

# Flutter
##  User Side
| Section| Strategy | Used for  |Benefit |Responsible|
|-------------|------------|---------------|------------------------|----------------|
| Home-Loyalty Rate|Future | Used in the UserLoyaltyRankingPage to asynchronously fetch the loyalty rates of restaurants via visitVM.getWeeklyLoyaltyRates() before rendering.   | Prevents the UI from freezing while data is fetched; allows showing a loading indicator and then updating once data arrives.| Daniela Torres |
| Home-Loyalty Rate|Future con Handler | Used in the onTap() of each restaurant card in UserLoyaltyRankingPage, where .then() handles the Firestore fetch (FirebaseFirestore.instance.collection("Restaurants").doc(...).get().then(...)). | Runs Firestore queries in the background and executes UI navigation to the detail page, only when data retrieval is complete it keeps interactions smooth and responsive.| Daniela Torres |
| Home-Loyalty Rate|Future con handler + Future con async/await |Used in the PopularityViewModel and VisitViewModel, combining async/await for network calls with .then() handlers for UI transitions. For example: calculating weekly popularity (await _visitsRepository.getWeeklyVisitCounts()) and then updating the Provider state. |Allows chaining background operations while maintaining readable asynchronous code. It prevents from blocking the UI and ensures sequential logic such as (data → computation → UI update). | Daniela Torres |
| Home-Loyalty Rate|Stream |Used in UserLoyaltyRankingPage via StreamBuilder<QuerySnapshot> to listen in real time to the Restaurants Firestore collection. |Enables live updates of restaurant data, names, ratings, etc. without reloading or refreshing the screen which is perfect for real-time loyalty rankings. | Daniela Torres |
| Home-Loyalty Rate|Isolates|Used conceptually through Flutter’s concurrency model when computing loyalty and popularity data (inside getWeeklyLoyaltyRates() and calculateWeeklyPopularity()), which runs heavy data aggregation off the UI thread. |Distributes work across background isolates to avoid blocking animations and user interactions, improving app performance on lower-end devices. | Daniela Torres |

##  Restaurant Side
---

# Caching Strategies

# Swift 

##  User Side



##  Restaurant Side

# Flutter
##  User Side

| Section| Strategy | Used for| Implementation |Benefit |Responsible|
|-------------|------------|---------------|--------------|------------------------|----------------|
| Home-Review|CachedNetworkImage| Efficient image caching for user profile pictures and review photos inside UserReviewHistoryPage. |Each review image is rendered using: dart CachedNetworkImage(imageUrl: review.imageUrl!) This library automatically stores downloaded images in both memory and disk cache. When the same image URL is requested again, it is retrieved instantly from the local cache instead of performing another network call.  | <ul><li>Improves scrolling and UI responsiveness.</li><li>Reduces bandwidth consumption and Firebase Storage requests.</li><li>Allows images to persist temporarily when offline (eventual connectivity support).</li></ul>| Daniela Torres |
| Home-Review|LRU Cache| Custom in-memory data caching for review objects inside UserReviewHistoryPage, implemented via ReviewCache(capacity: 50).|Structure: The ReviewCache uses a Least Recently Used (LRU) algorithm implemented through a LinkedHashMap that maintains access order. If capacity is reached, the least recently accessed one is removed. | Prevents repeated Firestore reads for recently viewed reviews.It improves performance by keeping hot data in memory.Also optimizes memory use through automatic eviction of stale entries. Finally, LRU was chosen over a simple Map because it automatically handles data eviction and keeps access time complexity at O(1)| Daniela Torres |


##  Restaurant Side