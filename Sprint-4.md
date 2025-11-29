
# 1. Implemented Features
| Feature | View | Description | Characteristics | Platform |Sprint| 
| -------- | ------- | ------- | ------- | ------- | ------- | 
| User autenthication | Login | Allows the user to login. | User Authentication | Flutter and Kotlin | 2 |
| Nearby events | Main Page | Show nearby events based on user location. | Context-aware feature (sort based on user location) / Uses phone sensors (GPS) | Flutter and Kotlin | 2 |
| User profile tab (GET) | Profile page | Allows the user to consult its information (username, sports, rating, bio, booked events and posted events) | This feature directly connects to the backend to retrieve information about the logged user | Kotlin and Flutter | 2 |
| User Registration | Signup/Create Account | Allows user to create a user with email and password and then to create the account with username, prefered sports and description to then register it all in the database | User Registration connected to Firebase | Kotlin and Flutter | 2 |
| Sign out | Profile | Allow the user to signout of the account they are signed in | This feature eliminates the stack of preview views so that the person can not go back in by pressing the back button | Kotlin and Flutter | 2 |
| Edit Profile | Edit profile | Allows the user to edit the profile, things such as username, sports, description and profile picture can be changed| It updates instantly the changes the user made in firebase so that is always up to date and it locally storages the user profile picture so ti can load faster | Kotlin and Flutter | 3 |
| Event Search and Recommendation | Search Tab | Shows a list of recommended events based on the user's favorite sports, and a general list of all upcoming events. | Context-aware feature (recommendations) / Offline capability (Firestore's cache) / Scalable (paginated event loading). | Kotlin | 3 |
| Event Detail View | Event Detail Dialog | Allows the user to see detailed information about a specific event by clicking on it from any list (Main Page or Search). | Modular and reusable component (dialog) that retrieves specific event data from the backend by its ID. | Kotlin and Flutter | 3 |
| Event Listing & Search | Search Tab | Displays a paginated list of all upcoming events and includes a search bar to filter them by name. | Scalable (loads events in pages to save memory and data) / Supports local search for instant results / Works offline with cached data. | Flutter and Kotlin | 3 & 4|
| Create a new Event | Create Event View  | Allows the user to create a new event with title, description, Sport, Skill level, Venue, Max participants, start and end time.  | Connected to Firestore for queries, does multiple logic checks before creating a new event. Has a cache for saving form data. | Flutter and Kotlin | 3 |
| Reserve an Event | Event Detail Slider | Allows the user to create a reservation to event or cancel it.  | Connected to Firestore for queries. Has a reactive view to changes | Flutter and Kotlin| 3 |
|View Created Events by user| Profile|The user can now visualize the events that the user has created| This feature is viewed in the section of posted events where it's shown the name and the sport of the event| Flutter and Kotlin| 4 |
|Edit Created Events| EditEvent (new view)| The user can edit the name, description and sport of the events created that are in the profile | In this case to avoid problems between user and the usage of the edition tool, tha user cannot edit the time of the event or the amount of people|Flutter and Kotlin| 4 |
|View Booked Event Details| BookedEventDetail (new view)| The user can tap on an "upcoming" event from their profile to see its full details on a dedicated screen.| This view shows comprehensive information, including location, participant count, description, and provides the option to cancel the reservation. It fetches data from both the "events" and "venues" collections.|Flutter and Kotlin | 4 |
|Cancel Booking| BookedEventDetail | The user can cancel their reservation for an event directly from the event's detail screen.| When a user cancels, the booking document is deleted, and the booked counter on the event document is atomically decremented, freeing up a spot for other users in real-time.| Flutter and Kotlin| 4 |
|Favorite Events| Events List | Allows users to mark specific events as favorites so they can easily access them later. Enhances user engagement by letting users personalize their event experience.|Users can add or remove events from their favorites list, and favorited events are visually highlighted. All saved events appear in a dedicated “Favorites” section, with favorites stored persistently|Kotlin| 4 |

***

# 2. Business Questions
| **Business Question** | **Type** | **Rationale** | **By** | Sprint |
|------------------------|-----------|----------------|---------|---------|
| How long does it take to log into the app? | 1 | It helps identify potential issues in the Login process. | Pablo M | 2 |
| How many users book at least an event monthly? | 1 | It measures usage frequency and engagement. Pure telemetry, internal monitoring. | Lucia Castillo | 2 |
| What is my average rating given by other players? | 2 | It helps the user see and evaluate its impact on booked and/or assisted matches. It is also a metric to define if a user should be punished. | Juan C. Ibáñez |2 |
| How long does it take to Sign up into the app? | 1 | It helps to identify problems during the registration process | Juan David Valencia | 2 |
| What is the daily average of petitions done to the app? | 1 | This allows developers to measure how much activity the app is getting and see usage trends | Juan Camilo Beltran | 2 |
| What are the most booked events? | 2 | Give the user information about the booked state of an event to help them make a choice. | Juan Camilo Ibáñez | 3 |
| Which are the most requested sports in a given area? | 4 | Useful for event planners and third parties (e.g., government agents) to promote popular activities. | Juan Camilo Beltrán | 3 |
| When does the user usually train (morning, afternoon, evening)? | 2 | To send reminders and recommendations at optimal times. | Juan David Valencia | 3 |
|Which view is more used for exploring events — the map view or the event list? | 3  | To decide which interface view is more effective. | Lucía Castillo | 3 |
| Which sports are most likely to attract players with a pro skill level? | 2 | Give the user information about sports with higher skilled player engagement. | Pablo Méndez | 3 |
| What is my current level of activity in the community? | 2 | Provide the user with a quick, at-a-glance summary of their engagement (events they've created vs. events they've joined) to give them a sense of their contribution and participation.| Juan Camilo Ibáñez | 4 |
| Which venues have the highest cancellation or no-show rates? | 4 | This may show venues that are innaccesible in one way or another. | Juan Camilo Beltrán | 4 |
| What is the amount of events created for each sport? | 3 | Provide the developers guidance in which sport is the one that the popeple are focusing more to create events so that strategies can be created to also improve  the experience in the other sports | Juan David Valencia | 4 |
| Which are the top 5 venues with the highest number of events during the week? | 4 | This question aims to extract insights from the available data to understand venue performance and event distribution. The information can help the business identify high-performing venues, optimize resource allocation, and uncover opportunities for strategic or commercial decision-making. | Lucía Castillo | 4 |
| What is the rating of event organizers/sites? | 2 | This allows the user to make more informed decitions regardin the matches that they wanna attend. | Pablo Méndez | 4 |


***

# 3. Value Proposition of the app
### Sport Link – Empowering Athletes to Achieve More

Sport Link is designed to put athletes at the center of their sports journey. From discovering new events and tracking personal performance to connecting with like-minded players and accessing tailored resources, Sport Link transforms how athletes engage with group sports, making every experience more rewarding and efficient.

What Athletes Gain:
* Seamless Event Discovery: Find and join sports events that match your sport, skill level, and schedule with real-time availability and personalized recommendations, so you never miss an opportunity to play.​

* Community & Connection: Connect with other athletes, build your sports network, and foster lasting relationships social sharing.

* Personalized Experience: Customize your profile, showcase achievements, and earn badges that highlight your skills and dedication, building your reputation within the sports community.​

* Motivation: Stay inspired by connecting with teammates, sharing achievements, and participating in community challenges. 

Sport Link is more than just an event finder—it’s your personal sports companion, designed to help you discover, grow, and connect, making every aspect of your athletic life easier, more engaging, and more fulfilling.

***

# 4. Eventual Connectivity Strategies

## Kotlin

###  Edit Posted Events

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/342965c8-68ee-4c29-94f1-65150dadcc3a" />

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/120dbbfc-c50b-49e1-b915-5fa5900a2c35" />

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/e3832ea9-e21b-4fa2-8714-414ad8d833de" />

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/9475f629-d800-40d8-86e3-f7b9d87fca0e" />


 If the internet fails or if the phone is offline, the app still lets you go in to the profile page after updating and event but the format is temporarly saved so that as soon as the device gets connection again the udated event is updated in firebase.

###  Search Tab

<img width="360" height="800" alt="image" src=https://github.com/user-attachments/assets/486c343e-c449-4d94-b7b0-45ea157472b7 />

Usage of toasts that describe connection errors. This is related to a caching strategy implemented in the same view where it beggins consulting Internet, then cache, and finally brings up the error and doesn't show the "All Events" section.

## Flutter

For most views, if no connectivity is detected, the view shows cached data (if that view shows any data) and stops the user to make any transactions to the database with appropiate messages informing the user there is no internet connection. 

### Login 

<img width="410" height="908" alt="image" src="https://github.com/user-attachments/assets/02cfebee-69f7-41a0-b086-3015e2edd6bb" />

### Register 

<img width="407" height="915" alt="image" src="https://github.com/user-attachments/assets/49d27728-f128-4b80-89fd-2d6075c7520b" />

### Map View

<img width="407" height="906" alt="image" src="https://github.com/user-attachments/assets/a61a1e8d-8deb-47ca-ab23-5d38451dd601" />

### Create Event View 

<img width="407" height="906" alt="image" src="https://github.com/user-attachments/assets/c193604f-343f-4a41-862b-b617148b5647" />

### User Profile View

<img width="413" height="904" alt="image" src="https://github.com/user-attachments/assets/06c78b7f-f72b-4aa6-9bf5-89a027796412" />

### Edit Profile 

<img width="401" height="908" alt="image" src="https://github.com/user-attachments/assets/aa7b4c2d-e8b9-470a-93ab-f2f3716e47f5" />

### Event Detail 

<img width="409" height="910" alt="image" src="https://github.com/user-attachments/assets/dae9fb0f-52d7-4306-a53a-24c6250a9ec6" />

### Edit Event 

<img width="406" height="908" alt="image" src="https://github.com/user-attachments/assets/9def7379-b896-482d-bd96-0c275a3a5497" />



***

# 5. Local storage strategies

## Kotlin
In this sprint, we implemented a hybrid local storage strategy (storing event IDs along with a partial cache of event data) in the client-side data layer of the application, specifically in the module responsible for managing user favorites. This strategy was chosen because it offers a balance between lightweight storage and fast access to frequently viewed content.

The goal of this approach is to improve performance and user experience. By maintaining a partial cache (such as the event name, date, and thumbnail), the application can display favorite events instantly without waiting for new network requests. At the same time, storing only essential data helps reduce storage usage and avoids duplicating the entire event dataset on the device.

The implementation works as follows:

* When a user marks an event as a favorite, the application stores its ID and a subset of its relevant fields in local storage.

* When the application starts or the favorites view is opened, the application loads this partial cache immediately to render the user interface quickly.

* In the background, the application checks for updated event information on the server. If changes are detected, the cached data is updated to ensure accuracy.

* This hybrid model guarantees fast load times, efficient use of local storage, and up-to-date event information, providing a smooth and responsive user experience.

## Flutter

No local storage strategies where implemented for flutter. 

***

# 6. Multi-threading strategies

## Kotlin

Main-Safe Repositories strategy: we first make sure we understand the architecture, and then we implement the code so that the ViewModel never has to worry about which thread to use; instead, we ensure that the Repository is always safe to call from the main thread. For Posted Events (read), we wrap the call to the EventServiceAdapter inside withContext(Dispatchers.IO) in getPostedEvents, allowing the ViewModel to trigger the operation on the main thread while we perform all network and data processing on the IO dispatcher. For Edit Event (write), we apply the same pattern in updateEvent, keeping UI actions on the main thread while the actual update runs in the background. We do this for three reasons: (1) to maintain clear separation of concernsour ViewModel focuses on presentation while our Repository handles thread management because it knows the data source is slow; (2) to prevent UI jank by moving JSON parsing, network overhead, and object mapping off the main thread; and (3) to ensure scalability, if we later add caching, local databases, or heavier processing, we can expand the Repository without changing the ViewModel.



## Flutter

In Flutter, the app’s multithreading approach was built mainly around asynchronous programming using Futures and Streams, which allow work to run on background threads without blocking the user interface. All Firestore database operations were executed using asynchronous Futures so the app could pause and wait for the server’s response without freezing the UI. A clear example of this is found in the Profile View: a Future and its corresponding callback were used to show the user’s basic profile information immediately, while additional data, such as upcoming events or posted events, continued loading in the background. Since these details require several database queries, using asynchronous calls prevents delays from affecting the responsiveness of the screen.

The application also relied on three different Streams, each serving a specific purpose. One Stream continuously listened for changes in the user’s authentication state to detect logouts or login status updates. Another Stream monitored the device’s network connectivity, ensuring that the app could react dynamically to internet availability. The third Stream was used in the Map View to track real-time position updates; this allowed the map markers or the user’s location to refresh as soon as new coordinates were available. In general, in the Flutter app, this multi-threading strategies serve 3 main purposes: 

- Keeps the UI responsive
- Improves perceived performance
- Enables real-time updates


***

# 7. Caching strategy

## Kotlin

To improve the user experience and app resilience, a caching strategy was implemented for the Profile screen. Previously, the app relied on active network requests to fetch the user's "Posted Events" and "Upcoming Events" every time the screen was opened.
We have now integrated a "cache-first" data loading mechanism using Room, a local database library. When the user navigates to their profile, the app now performs the following steps: 
* Instant UI Population
* Background Data Sync
* UI Refresh
<br>
This implementation provides a significant performance boost, creates a much smoother user experience by removing wait times, and enables key offline functionality, allowing users to view their personal event schedules even without an internet connection.

## Flutter

In Flutter, the app incorporated several caching strategies to improve performance and reduce unnecessary network operations. Two key packages were used for this purpose: flutter_cache_manager and cached_network_image. The CacheManager was integrated into the Create Event ViewModel to temporarily store the state of the event creation form. This approach ensures that if the user pauses or navigates away before completing the event, the partially entered data remains available, allowing them to resume the process later without losing progress.

The CachedNetworkImage package was used within the View Profile ViewModel to locally cache the user’s profile picture. Instead of downloading the image every time the profile screen loads, the cached version is retrieved immediately, which significantly improves loading speed and reduces data consumption.

Additionally, Firestore’s local caching was activated by enabling persistence. This allows Firestore to store recently accessed documents on the device, making them available even without an active internet connection. Despite this, Firestore’s cache does not fully eliminate the latency caused by its synchronization model, meaning that queries can still exhibit slow performance when syncing with the backend.

***

# 8. Micro-optimization strategies

## Kotlin

### Microoptimization #1: Resource Compression at the Source (Resource Compression)
**Pre-microoptimization (saving image at 100%)**

<img width="621" height="46" alt="image" src="https://github.com/user-attachments/assets/efdc6af9-7854-4aa8-863d-34f9fc09874e" />

<img width="916" height="462" alt="image" src="https://github.com/user-attachments/assets/018cddb8-255f-44a6-b9da-bbc031fb3d7a" />


**With Microoptimization (saving image at 75%)**

<img width="567" height="23" alt="image" src="https://github.com/user-attachments/assets/2daa1566-2820-4722-be5d-046c6ecc99ad" />

<img width="916" height="462" alt="image" src="https://github.com/user-attachments/assets/4932cad8-2f4d-4225-9f19-c11da2306aa5" />

When saving the image, we use bitmap.compress(Bitmap.CompressFormat.JPEG, 75, ...) instead of saving it at 100% quality or in PNG format. Significantly reduces the file size on disk (micro-optimization of storage) and speeds up read/write operations

### Micro-optimization #2: Avoiding Frequent findViewById Calls (BookedEventDetailFragment)

**Justification**

The findViewById() method, while functional, introduces a performance overhead as it traverses the view hierarchy at runtime to locate a specific view. Calling this method multiple times, especially in a complex layout, can delay the rendering of the UI.
The modern and recommended approach is to use View Binding. This feature generates a binding class for each XML layout file. This class contains direct references to all views that have an ID, providing two main benefits:
•Performance: It eliminates the runtime cost of traversing the view hierarchy, as the references are resolved at compile time.
•Null and Type Safety: It prevents NullPointerException errors from invalid view IDs and ensures type safety, as the properties in the binding class have the correct view types.

**Before Optimization**

Initially, the BookedEventDetailFragment retrieved each view reference individually using findViewById() within the onViewCreated() lifecycle method.

<img alt="Captura de pantalla 2025-11-27 212344" src="https://github.com/user-attachments/assets/4ff1ce2c-e8bf-4955-837c-8fcca76b0d80" />

**Profiler Analysis (Before)**

<img alt="Captura de pantalla 2025-11-27 213615" src="https://github.com/user-attachments/assets/757a4c8e-cb06-4155-97af-1ff69540ca4c" />


The profiler trace for onViewCreated shows multiple calls to findViewById(), each contributing to the fragment's setup time. While each call is fast, their cumulative effect is measurable.

**After Optimization**

We refactored the fragment to use the auto-generated FragmentBookedEventDetailBinding class. This removes all findViewById calls and provides direct, safe access to the views.

<img alt="Captura de pantalla 2025-11-27 213848" src="https://github.com/user-attachments/assets/bd168c12-81c5-43c6-9554-608d2b5a08d1" />


**Profiler Analysis (After)**

<img alt="Captura de pantalla 2025-11-27 214114" src="https://github.com/user-attachments/assets/b37b775d-7c11-4555-8911-c05028194df5" />

The new profiler trace for onViewCreated shows the complete absence of findViewById() calls. The fragment setup is now more efficient, as all view references are accessed directly. This also implicitly implements optimization #12 (proper lifecycle usage) by nullifying the binding reference in onDestroyView(), preventing memory leaks.

### Micro-optimization #3: Avoiding Unnecessary Object Creation (BookedEventDetailFragment)

**Justification**
Creating new objects, especially within frequently called methods or loops, puts pressure on the Garbage Collector (GC). While modern GCs are highly efficient, excessive object churn can still lead to short pauses or "stutters" in the UI. The SimpleDateFormat class is a prime example of a relatively heavy object to instantiate. Creating it repeatedly inside a LiveData observer—which can be triggered multiple times—is inefficient.

**Before Optimization**

In our initial implementation, new SimpleDateFormat objects were instantiated every time the eventDetails LiveData emitted a new value.

<img alt="Captura de pantalla 2025-11-27 214620" src="https://github.com/user-attachments/assets/dccb9ae7-b692-4f93-b4a2-24ea0772f0ee" />

**Profiler Analysis (Before)**

<img alt="Captura de pantalla 2025-11-27 214904" src="https://github.com/user-attachments/assets/ee3ef906-4d3b-4eaf-8f4d-c5ae86ac344b" />

The profiler shows the SimpleDateFormat constructor being called within the execution block of the LiveData observer. This indicates repeated object creation and subsequent garbage collection.

**After Optimization**

We moved the instantiation of the SimpleDateFormat objects to be class-level properties. This ensures they are created only once when the fragment is initialized and are then reused for all subsequent data updates.

<img alt="Captura de pantalla 2025-11-27 215025" src="https://github.com/user-attachments/assets/dcd61adf-97cf-449f-906b-d0522204deb5" />

**Profiler Analysis (After)**

<img alt="Captura de pantalla 2025-11-27 215159" src="https://github.com/user-attachments/assets/bbd58b02-09d7-4d5a-a224-3fd170be2a88" />

The profiler trace now shows that the SimpleDateFormat constructors are no longer called from within the observer block. The execution is cleaner and generates less memory "garbage," leading to a more efficient update cycle and reduced load on the Garbage Collector.

## Flutter
### Micro-optimization #1: Avoiding Unnecessary Object Creation (InputFormatter)
<img width="571" height="608" alt="image" src="https://github.com/user-attachments/assets/7cb9e5c2-c7e0-4c19-9cfb-6f682d50aa97" />

In the file event_search.dart there is an InputFormatter object that is created every time the main widget is built. To minimize this creation of an object that doesnt change the micro-optimization aplied is to simply create the object outside the main body of the widget. This way it doesnt result in unnecesary CPU usage.

<img width="845" height="642" alt="image" src="https://github.com/user-attachments/assets/a482a1c1-b3dc-48de-8344-51da8ebac462" />
<br>
Before:
<img width="1233" height="629" alt="image" src="https://github.com/user-attachments/assets/2467dcb0-d804-44c8-9f3a-d10274b08a41" />
<br>
After:
<img width="1015" height="716" alt="image" src="https://github.com/user-attachments/assets/176a34f9-7185-435e-9be8-7f35d2e73814" />


<br><br>

### Micro-optimization #2: LAbeling several wirgets with the keyword cost
<img width="737" height="779" alt="image" src="https://github.com/user-attachments/assets/fc10521c-17f5-4933-82b6-f6e8511763ab" />

This micro-optimization helps reduce the complexity of the widget tree by specifing which widgets are constant. This allows the compiler to not waste any extra resorces, be it memory or CPU calculatin this widgets. By itself is not a big deal but when we deal with complex widgets it could make a big difference.

***

# 9. Ethics Video
https://uniandes-my.sharepoint.com/:v:/g/personal/d_castillop_uniandes_edu_co/IQDRDBIi5uAkTYXk0aNs70oiARca2ZdvkaXflf029maE24Y?e=Tmn4ff