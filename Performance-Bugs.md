# Swift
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