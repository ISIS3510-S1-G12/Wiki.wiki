## 1. Identify single points of failure (SPoF) in your app

## 2. What features will require an offline experience?

## 3. Storage limitations in the device

## 4. The offline/fallback resources to be used (e.g., images)

## 5. What is going the happen the first
Data fetching strategies
 At launch time: the app checks if the user is already authenticated in Firebase.
 If not, the registration or login screen is displayed. After registration, if the user is a restaurant owner, they are redirected to a form to create their restaurant profile, which is uploaded to Firestore.
At launch time (background fetch): the app can load basic configuration data or cached restaurants from Firebase in the background while the user interacts with the UI.
Pull (on user demand): restaurant data, reviews, and filters are retrieved from Firebase Firestore each time the user navigates or refreshes a section (e.g., home page, restaurant details).
Expiration policy: cached restaurant data may be updated every few minutes or when the user performs a manual refresh.
Via notification (push): optional notifications can be triggered when new reviews or updates are available for a restaurant.


## 6. Data expiration policy

## 7. How are you going to detect eventual connectivity events? On demand? with a background service?