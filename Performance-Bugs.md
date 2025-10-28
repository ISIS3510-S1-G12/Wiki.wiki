# Swift

## 1. Performance Points of Failure (PPoF) in the SUMAQ App

### HTTP Requests
1. **RestaurantsRepository.swift** — `all()`  
   Loads all restaurants without pagination → high network usage and slow load.

2. **OffersRepository.swift** — `listAll()`  
   Loads all offers without pagination → excessive data transfer.

3. **ReviewsRepository.swift** — `listForRestaurant(restaurantId:)`  
   Fetches all reviews at once → large payload for popular restaurants.

4. **DishesRepository.swift** — `listForRestaurant(uid:)`  
   Loads all dishes for a restaurant → large payload for extensive menus.

5. **UsersRepository.swift** — `getManyBasic(ids:)`  
   Sequential chunked queries → multiple sequential network calls.


### Local I/O Access
6. **ImageCache.swift** — `downsampled()`  
   Performs heavy image processing on the main thread → UI freezes.


### Long Tasks Running Locally
7. **MapController.swift** — `loadRestaurants()`  
   Sequential geocoding loop → blocks main thread and delays map load.


### Painting Data to Scrollable Lists
8. **HomeUserView.swift**  
   Renders all restaurant cards at once → memory spike and lag, no lazy loading.

9. **UserRestaurantDetailView.swift**  
   Renders all dishes, offers, and reviews in tabs simultaneously → UI slowdown.


### Bitmaps Usage
10. **RemoteImage.swift** — `load()`  
    Downloads full-resolution images and decodes on main thread → high memory and UI blocking.

----
## 2. Locations in the Code Involved with the PPoFs

1. **RestaurantsRepository.swift** — lines **20–28**  
   `all()` method fetching all restaurants without pagination, causing high network usage and long initial load.

2. **OffersRepository.swift** — lines **26–36**  
   `listAll()` method loading all offers at once, increasing latency and bandwidth usage.

3. **ReviewsRepository.swift** — lines **88–101**  
   `listForRestaurant(restaurantId:)` fetching all reviews in one call, creating large payloads for popular restaurants.

4. **DishesRepository.swift** — lines **69–82**  
   `listForRestaurant(uid:)` loading all dishes for each restaurant, generating large requests for big menus.

5. **UsersRepository.swift** — lines **143–162**  
   `getManyBasic(ids:)` performing sequential Firestore chunked queries, leading to multiple round trips.

6. **ImageCache.swift** — lines **28–43**  
   `downsampled()` method running CGImage operations on the main thread, blocking UI during heavy image processing.

7. **MapController.swift** — lines **22–70**  
   `loadRestaurants()` performs sequential geocoding inside a loop, blocking the main thread and slowing map load.

8. **HomeUserView.swift** — lines **84–106, 143–148**  
   Renders the entire list of restaurants at once without lazy loading, causing UI lag and high memory consumption.

9. **UserRestaurantDetailView.swift** — lines **435–499**  
   Loads and renders all dishes, offers, and reviews at once across tabs, impacting rendering performance.

10. **RemoteImage.swift** — lines **32–61**  
    `load()` downloads and decodes large full-resolution images on the main thread, resulting in UI freezes and memory spikes.


----

## 3. Execution Decision for Each PPoF 

### HTTP Requests
1. **RestaurantsRepository.swift** — `all()`  
   **Execution:** Async function  
   **Reason:** Network-bound task; should be awaited asynchronously using Firestore async APIs with pagination.  

2. **OffersRepository.swift** — `listAll()`  
   **Execution:** Async function  
   **Reason:** Network call that must not block the main thread; should run asynchronously with proper pagination and caching.  

3. **ReviewsRepository.swift** — `listForRestaurant(restaurantId:)`  
   **Execution:** Async function  
   **Reason:** Fetching large payloads from Firestore must run asynchronously; UI should only update after awaited results.  

4. **DishesRepository.swift** — `listForRestaurant(uid:)`  
   **Execution:** Async function  
   **Reason:** Firestore queries should be asynchronous to prevent UI delays and allow batched pagination.  

5. **UsersRepository.swift** — `getManyBasic(ids:)`  
   **Execution:** Worker thread + Async function  
   **Reason:** Multiple batched queries in loops; should run concurrently using `TaskGroup` or background queue to avoid sequential waits.  


### Local I/O Access
6. **ImageCache.swift** — `downsampled()`  
   **Execution:** Worker thread  
   **Reason:** Heavy image downsampling using CGImage should never block UI; move processing to a background queue or `Task.detached`.  


### Long Tasks Running Locally
7. **MapController.swift** — `loadRestaurants()`  
   **Execution:** Worker thread + Async function  
   **Reason:** Geocoding multiple addresses must use background concurrency (`TaskGroup` with limited parallelism) to avoid blocking the main thread.  


### Painting Data to Scrollable Lists
8. **HomeUserView.swift**  
   **Execution:** No need for worker thread  
   **Reason:** Rendering must stay on the main thread, but data fetching should be asynchronous; implement `LazyVStack` for efficient rendering.  

9. **UserRestaurantDetailView.swift**  
   **Execution:** No need for worker thread  
   **Reason:** UI rendering stays on main thread; use async tab data loading and pagination to prevent heavy rendering.  


### Bitmaps Usage
10. **RemoteImage.swift** — `load()`  
    **Execution:** Worker thread + Async function  
    **Reason:** Downloading and decoding large images should occur off the main thread; use async URLSession and background decoding to prevent UI blocking.

----


## 4. Optimization Strategy for Each PPoF

### HTTP Requests
1. **RestaurantsRepository.swift — `all()`**  
   **Strategy:**  
   - **Pagination by cursor** (`limit`, `startAfter`)  
   - **Server-side projection** (only fields for card list)  
   - **SWR cache** (show cached page, refresh in background)  
   - **Async function** with cancellation support  
   - **Prefetch next page** when scroll nears end

2. **OffersRepository.swift — `listAll()`**  
   **Strategy:**  
   - **Order + limit on server** (e.g., `orderBy(createdAt desc)`)  
   - **Pagination** (page size 20–30)  
   - **Result caching** (in-memory LRU + disk)  
   - **Async function** + retry with backoff

3. **ReviewsRepository.swift — `listForRestaurant(restaurantId:)`**  
   **Strategy:**  
   - **Infinite scroll pagination** (e.g., 20 per page)  
   - **Lightweight DTO** (omit heavy/user extras)  
   - **Index/query by `restaurantId + createdAt`** to avoid client-side sort  
   - **Async function** with debounce when filters change

4. **DishesRepository.swift — `listForRestaurant(uid:)`**  
   **Strategy:**  
   - **Segmented queries** by category/tab + **pagination**  
   - **Cache per category** (mem+disk)  
   - **Prefetch only visible section**  
   - **Async function** (cancel previous loads on tab switch)

5. **UsersRepository.swift — `getManyBasic(ids:)`**  
   **Strategy:**  
   - **Concurrent batching** with **`withTaskGroup`** (limit 3–4 in flight)  
   - **Deduplicate IDs** before querying  
   - **LRU cache** of user basics (keyed by id)  
   - **Async function**; fall back to partial results if some batches fail


### Local I/O Access
6. **ImageCache.swift — `downsampled()`**  
   **Strategy:**  
   - Move downsampling to **background worker** (`Task.detached`)  
   - **Compute target size** from container and downsample accordingly  
   - **NSCache with cost** (bytes) + raise cap; **disk cache** for thumbnails  
   - **Pool CGImageSource** or reuse buffers to reduce allocations


### Long Tasks Running Locally
7. **MapController.swift — `loadRestaurants()`**  
   **Strategy:**  
   - **Concurrent geocoding** via **`withTaskGroup`** with **bounded concurrency** (e.g., 3–5)  
   - **Persistent cache** of coordinates (key: normalized address) with **TTL**  
   - **Coalescing**: skip duplicate addresses in the same run  
   - **Async function** + **cancellation** when view disappears


### Painting Data to Scrollable Lists
8. **HomeUserView.swift**  
   **Strategy:**  
   - Replace with **`LazyVStack`** + **`ScrollViewReader`**  
   - **Paged fetching** tied to scroll position  
   - **Skeletons/placeholders** (`.redacted`) while loading  
   - **Stable IDs** and avoid heavy `onAppear` work

9. **UserRestaurantDetailView.swift**  
   **Strategy:**  
   - **Lazy load per tab** (fetch on appear)  
   - **Pagination within each tab** (menu/offers/reviews)  
   - **Memoize** computed data per tab to avoid recomputation on switches  
   - **Prefetch** only the next page of the **active** tab


### Bitmaps Usage
10. **RemoteImage.swift — `load()`**  
    **Strategy:**  
    - **Async download** with **`URLSession`** + **`URLCache`** and ETag  
    - **Off-main decoding + downsampling** to target view size  
    - **Memory + disk image cache** (keyed by URL + size variant)  
    - **Placeholders**; **defer high-res** until cell is settled (cancel on reuse)


# Flutter
## 1. List of Performance Points of Failure

| # | PPoF Category | Description |
|:-:|----------------|-------------|
| 1 | HTTP Requests | Fetching restaurant and user data from Firebase Firestore. |
| 2 | Local I/O Access | Reading and writing cached restaurant data (SharedPreferences or Hive). |
| 3 | Long Tasks Running Locally | Geocoding restaurant addresses into coordinates. |
| 4 | Painting Data to Scrollable Lists | Rendering long restaurant lists in ListView.builder(). |
| 5 | Bitmaps Usage (Images) | Displaying Base64 or network restaurant images. |
| 6 | Map Rendering | Showing multiple restaurant markers in FlutterMap. |
| 7 | Frequent Callbacks | Tab changes and Firebase stream listeners that update UI often. |

## 2. Code Locations Involved with Each PPoF

| PPoF | File  | How |
|------|-----------------|----------------|
| HTTP Requests | /viewmodels/restaurant_viewmodel.dart fetchRestaurants() | Calls Firestore via _restaurantRepo.getRestaurants() |
| Local I/O Access | /views/pages/user/user_home_page.dart | Uses SharedPreferences for offline restaurant caching |
| Long Tasks Locally | /views/pages/user/user_home_page.dart _loadRestaurantLocations() | Converts addresses into coordinates using |
| Painting Scrollable Lists | /views/pages/user/user_home_page.dart | Builds restaurant cards using ListView.builder() |
| Bitmaps Usage | `/views/widgets/restaurant_card.dart` | Displays images using Image.network() or Image.memory() |
| Map Rendering | /views/pages/user/user_home_page.dart | Renders map markers |
| Frequent Callbacks | /views/pages/user/user_home_page.dart | Listeners in TabController |

## 3. Execution Decision

| PPoF | Execution Type | Reason |
|------|----------------|--------|
| HTTP Requests | Async Function (Future) | Network operations must be non blocking. |
| Local I/O Access |  Thread (Isolate) | Disk access can block the main thread, isolates prevent UI frame drops. |
| Long Tasks Locally |  Thread (Isolate) | Geocoding multiple addresses is heavy for the CPU and should run in background. |
| Painting Scrollable Lists | Main Thread | Rendering must occur on the main thread. |
| Bitmaps Usage | Async Function and Cache | Image loading and decoding handled off thread. |
| Map Rendering | Main Thread | Map painting must run on UI thread. |
| Frequent Callbacks | Async Function  | Use debouncing to prevent excessive event triggers and re renders. |

## 4. Optimizatio Strategy for Each PPoF
| PPoF | Optimization Strategy| Justification |
|------|----------------|--------|
| HTTP Requests | Caching and Async function (Future) |This strategy uses local cahing to avoid repeated network calls. It allows Firestore to handle requests asynchronously with Future or Stream to prevent UI blocking |
| Local I/O Access |  Multi-threading (Isolate) and Caching |This allows to run disk read/write operations in an isolate to prevent UI frame drops. It implements caching layers to reduce frwquent I/O access.|
| Long Tasks Locally |  Multi-threading (Isolate) | It runs geocoding or address-to-coordinate conversions on a background isolate using compute() or a custom isolate to avoid blocking the main thread. |
| Painting Scrollable Lists | Micro-optimization, Lazy Loading and Widget Recycling | The strategy uses ListView.builder() which is already optimized, with efficient widget trees, constnat constructors and an AutomaticKeepAliveClientMixin for smootgscrolling in the app. |
| Bitmaps Usage |Caching, Async Loading and Memory Managment | It uses cached_network_image for disk/memory chacing, for being able to load images asynchronously, and resize or compress large images to reduce memory footprint. |
| Map Rendering | Main Thread Optimization and Marker Clustering| The Map rendering must stay on the UI thread, but it oprimizes vy reducing it's marker count, while using clustering and loading map layers lazily.|
| Frequent Callbacks | Async Function and Debouncing/Throttling | This strategy apply debouncing to event listeners and run async updates to reduce unnecessary re-renders |