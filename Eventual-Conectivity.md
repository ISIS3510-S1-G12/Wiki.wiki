## 1. Identify single points of failure (SPoF) in your app

## 2. What features will require an offline experience?

## 3. Storage limitations in the device

When designing a connectivity strategy for the SUMAQ app, storage limitations on the device are an essential consideration that directly influence how data synchronization and offline access are managed across platforms. On iOS, the app includes a 64 MB memory cache limit for images and stores temporary files in the device’s documents directory, which is subject to iOS’s dynamic storage management and the user’s available free space. These constraints require a careful balance between caching and on demand fetching, emphasizing efficient image compression and downsampling (currently set to a maximum dimension of 1600 px) to minimize file sizes. The connectivity strategy should include explicit policies for cache eviction and cleanup to prevent storage exhaustion and ensure the app remains responsive even on devices with limited capacity.  

On Android and Flutter, similar constraints apply. Both environments depend on system cache directories that can be cleared by the operating system at any time. The strategy should therefore prioritize progressive loading and selective prefetching of only essential restaurant and offer data, avoiding unnecessary duplication or retention of large files. Flutter’s cross platform caching should be configured with fixed size limits and automatic invalidation when space becomes constrained.  

Across all platforms, the dual storage design combining local caching with Firebase synchronization must handle low storage scenarios gracefully by scaling down cached data while preserving the integrity of critical information. The objective is to guarantee that core features like viewing restaurants, offers, and user information remain accessible, even if local storage becomes restricted, maintaining stability and user experience quality under varying device storage conditions.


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

In SUMAQ, data expiration focuses on keeping information relevant without deleting essential content such as restaurants, user profiles, or reviews. All key entities remain persistently stored in the local database and in Firebase, ensuring the app always has a complete dataset available, even when offline.

Expiration is applied only to temporary or fast changing attributes, mainly to control how often the app refreshes data rather than how long it is kept. For example, promotions, queue times, and crowd levels are revalidated every 10–15 minutes when connectivity is available. Other semi dynamic information like schedules, images, or ratings is refreshed every 24 hours, while static data such as restaurant names, locations, and menus has no expiration and is only updated when the backend signals a change or the user triggers a manual refresh.

Each stored object includes a timestamp (lastUpdatedAt) used to decide whether to fetch fresh data or use the cached version. If the device is offline, the app continues showing cached data even if the timestamp is old, marking it as “last updated X time ago” to maintain transparency.

This policy ensures SUMAQ stays reliable and consistent: core data never disappears, temporary data stays fresh when possible, and users always have access to useful information, both online and offline, without unnecessary downloads or data loss.

## 7. How are you going to detect eventual connectivity events? On demand? with a background service?