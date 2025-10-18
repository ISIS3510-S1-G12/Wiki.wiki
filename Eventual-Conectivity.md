## 1. Identify single points of failure (SPoF) in your app

- Firebase Services:  
  If any of these services fail or the user is offline, key features such as login, offer retrieval, and restaurant data become unavailable.

- Network Dependency:
  The app relies on real-time API calls to load restaurant lists, offers, and maps. A network outage prevents content loading and updates.

- Map SDKs:
  Require an active internet connection for map tiles, restaurant markers, and location search.

- Firestore Reads Without Cache: 
  On a fresh install or after cache clearing, there is no local data available, making the app unusable until the first successful sync.

## 2. What features will require an offline experience?

## 3. Storage limitations in the device

When designing a connectivity strategy for the SUMAQ app, storage limitations on the device are an essential consideration that directly influence how data synchronization and offline access are managed across platforms. On iOS, the app includes a 64 MB memory cache limit for images and stores temporary files in the device’s documents directory, which is subject to iOS’s dynamic storage management and the user’s available free space. These constraints require a careful balance between caching and on demand fetching, emphasizing efficient image compression and downsampling (currently set to a maximum dimension of 1600 px) to minimize file sizes. The connectivity strategy should include explicit policies for cache eviction and cleanup to prevent storage exhaustion and ensure the app remains responsive even on devices with limited capacity.  

On Android and Flutter, similar constraints apply. Both environments depend on system cache directories that can be cleared by the operating system at any time. The strategy should therefore prioritize progressive loading and selective prefetching of only essential restaurant and offer data, avoiding unnecessary duplication or retention of large files. Flutter’s cross platform caching should be configured with fixed size limits and automatic invalidation when space becomes constrained.  

Across all platforms, the dual storage design combining local caching with Firebase synchronization must handle low storage scenarios gracefully by scaling down cached data while preserving the integrity of critical information. The objective is to guarantee that core features like viewing restaurants, offers, and user information remain accessible, even if local storage becomes restricted, maintaining stability and user experience quality under varying device storage conditions.


## 4. The offline/fallback resources to be used (e.g., images)

The SUMAQ app currently applies a partial offline and fallback resource strategy on both iOS and Flutter to ensure basic usability when connectivity is lost, but this approach remains limited and requires further development. On iOS, the app uses a 64 MB memory cache for frequently accessed images and stores certain assets, such as locally saved review photos and restaurant-related graphics, within the device’s document directory and app bundle. Visual fallbacks are implemented through system icons (e.g., “photo” and “person.circle.fill”) and colored placeholders that appear when network images fail to load. The app also supports multiple image formats, including base64-encoded and locally referenced files, and contains a small number of bundled assets such as restaurant logos, food illustrations, and offer images to preserve minimal functionality when offline. However, iOS currently lacks comprehensive offline data synchronization, user feedback when the network is unavailable, and offline-first architecture for handling queued operations.  

On Flutter, offline behavior depends primarily on cached data retrieved from Firebase and images stored temporarily in the app’s cache directory. While this allows users to view some previously loaded content, there are still no dedicated fallback UIs or persistent offline data structures. Network errors are typically silent, providing little to no indication of the app’s offline state. To strengthen the overall connectivity strategy across platforms, SUMAQ would benefit from implementing prefetching of essential restaurant and favorite data, introducing an offline queue for user actions such as adding reviews or toggling favorites, and developing a richer set of placeholder assets to maintain visual consistency. Additionally, creating explicit offline UI states with user-facing messages, managing data synchronization automatically once connectivity is restored, bundling critical restaurant data within the installation package, and defining cache eviction policies would significantly improve reliability.  

In summary, while both iOS and Flutter incorporate basic fallback mechanisms like cached images and placeholders, a more robust and user aware offline experience is needed. Expanding the system to include offline action queuing, bundled critical data, and clear offline indicators would allow SUMAQ to sustain functionality, maintain user trust, and deliver consistent value even during network interruptions.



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

The app will detect connectivity events on demand and through real time listeners within the user interface layer rather than using a background service. Each time a network operation is triggered, such as fetching restaurants, offers, or user data, the app will first verify the current connectivity status. The system will subscribe to connectivity change events to react immediately when the network becomes available or unavailable. When the device goes offline, the application will notify the user with a banner or message and disable actions that require internet access. Once the connection is restored, cached data will synchronize automatically









ChatGPT puede cometer errores. Comprueba la información importante.
ChatGPT dice: Got it — here’s the same answer in Markdown code format **without mentioning Flutter or Swift**, written in a platform-agnostic way: ```markdown ## Connectivity Event Detection The app will detect connectivity events on demand and through real-time listeners within the user interface layer rather than using a background service. Each time a network operation is triggered, such as fetching restaurants, offers, or user data, the app will first verify the current connectivity status. The system will subscribe to connectivity change events to react immediately when the network becomes available or unavailable. When the device goes offline, the application will notify the user with an on-screen banner or message and disable actions that require internet access. Once the connection is restored, cached data will synchronize automatically. Continuous background monitoring will not be used to preserve battery life and comply with mobile operating system restrictions. ```
