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

Several features in SUMAQ would benefit from or require an offline experience to ensure usability and continuity when users temporarily lose connectivity for example, when they are inside university buildings or areas with poor signal. Since the app relies heavily on Firebase (which supports offline caching) and real-time data updates, the following features should be designed to function in offline mode:

Feature | Reason for Offline Support | Offline Data Stored | Behavior When Offline | Sync Behavior (When Online)
-- | -- | -- | -- | --
Favorites (User Side) | Users should access their saved restaurants even without internet. | Cached restaurant names, images, offers, and details. | Displays last known list and info from local cache. | Updates data automatically once connection is restored.
Restaurant Menu & Offers (Restaurant Side) | Restaurant owners may need to modify menus or offers during connection loss. | Locally stored menu and offer drafts. | Allows creation and editing of new items locally. | Uploads new or modified data to Firestore once online.
User Reviews | Users may want to post a review immediately after eating, regardless of connectivity. | Review text, photos, timestamps, and restaurant IDs. | Allows users to write reviews and attach images offline. | Queues and uploads reviews to Firebase once network returns.
Visited Button / Meal-Time Notifications | The feature depends mainly on local time and user input. | Visit status and local time events. | Allows marking restaurants as visited locally. | Syncs actions with Firestore automatically when back online.
Map View (Partial Support) | Users may still want to see last visited areas without network. | Cached OpenStreetMap tiles and last GPS location. | Displays static cached map tiles and markers. | Reloads live map and nearby data when connection returns.
Authentication Session Persistence | Prevent users from being logged out during temporary disconnections. | Cached Firebase Auth credentials. | Keeps session active and grants access to cached content. | Verifies session and refreshes tokens upon reconnection.


## 3. Storage limitations in the device

When designing a connectivity strategy for the SUMAQ app, storage limitations on the device are an essential consideration that directly influence how data synchronization and offline access are managed across platforms. On iOS, the app includes a 64 MB memory cache limit for images and stores temporary files in the device’s documents directory, which is subject to iOS’s dynamic storage management and the user’s available free space. These constraints require a careful balance between caching and on demand fetching, emphasizing efficient image compression and downsampling (currently maximum dimension of 1600 px) to minimize file sizes. The connectivity strategy should include explicit policies for cache eviction and ensure the app remains responsive even on devices with limited capacity.  

On Flutter, similar constraints apply. Both environments depend on system cache directories that can be cleared by the operating system at any time. The strategy should therefore prioritize progressive loading and selective prefetching of only essential restaurant and offer data, avoiding unnecessary duplication or retention of large files. 

Across all platforms, the dual storage design combining local caching with Firebase synchronization must handle low storage scenarios gracefully by scaling down cached data while preserving the integrity of critical information. The goal is to guarantee that core features like viewing restaurants, offers remain accessible, even if local storage becomes restricted, maintaining stability and user experience quality under varying device storage conditions.


## 4. The offline/fallback resources to be used (e.g., images)

The SUMAQ app currently applies a partial offline and fallback resource strategy on both iOS and Flutter to ensure basic usability when connectivity is lost, but this approach remains limited and requires further development. On iOS, the app uses a 64 MB memory cache for frequently accessed images and stores certain assets, such as locally saved review photos, within the device’s document directory and app bundle. Visual fallbacks are implemented through system icons (e.g., “photo” and “person.circle.fill”) and colored placeholders that appear when network images fail to load. The app also supports multiple image formats, including base64-encoded and locally referenced files. However, iOS currently lacks comprehensive offline data synchronization, user feedback when the network is unavailable, and offline first architecture for handling queued operations that will be implemented.  

On Flutter, offline behavior depends primarily on cached data retrieved from Firebase and images stored temporarily in the app’s cache directory. While this allows users to view some previously loaded content, there are still no dedicated fallback UIs or persistent offline data structures. To strengthen the overall connectivity strategy across platforms, SUMAQ would benefit from implementing prefetching of essential restaurant and favorite data, introducing an offline queue for user actions such as adding reviews or toggling favorites, and developing a richer set of placeholder assets to maintain visual consistency. Additionally, creating explicit offline UI states with user-facing messages, managing data synchronization automatically once connectivity is restored, bundling critical restaurant data within the installation package, and defining cache eviction policies would significantly improve reliability.  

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

The app will detect connectivity events on demand and through real time listeners within the user interface layer rather than using a background service. Each time a network operation is triggered, such as fetching restaurants, offers, or user data, the app will first verify the current connectivity status. The system will subscribe to connectivity change events to react immediately when the network becomes available or unavailable. When the device goes offline, the application will notify the user with a banner or message and disable actions that require internet access. Once the connection is restored, cached data will synchronize automatically. 

User actions such as posting reviews or marking favorites will be stored in offline queues and synced once the network returns. Clear UI messages will be there to inform users about their connection state, and Firebase’s offline persistence will maintain access to essential data. This hybrid approach ensures SUMAQ remains functional, transparent, and synchronized under eventual connectivity conditions, providing a consistent experience both online and offline.
