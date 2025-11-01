# 1. Implemented Features
| Feature | View | Description | Characteristics | Platform | 
| -------- | ------- | ------- | ------- | ------- | 
| User autenthication | Login | Allows the user to login. | User Authentication | Flutter and Kotlin | 
| Nearby events | Main Page | Show nearby events based on user location. | Context-aware feature (sort based on user location) / Uses phone sensors (GPS) | Flutter and Kotlin | 
| User profile tab (GET) | Profile page | Allows the user to consult its information (username, sports, rating, bio, booked events and posted events) | This feature directly connects to the backend to retrieve information about the logged user | Kotlin and Flutter | 
| User Registration | Signup/Create Account | Allows user to create a user with email and password and then to create the account with username, prefered sports and description to then register it all in the database | User Registration connected to Firebase | Kotlin and Flutter | 
| Sign out | Profile | Allow the user to signout of the account they are signed in | This feature eliminates the stack of preview views so that the person can not go back in by pressing the back button | Kotlin and Flutter | 
| Edit Profile | Edit profile | Allows the user to edit the profile, things such as username, sports, description and profile picture can be changed| It updates instantly the changes the user made in firebase so that is always up to date and it locally storages the user profile picture so ti can load faster | Kotlin and Flutter | | Event Search and Recommendation | Search Tab | Shows a list of recommended events based on the user's favorite sports, and a general list of all upcoming events. | Context-aware feature (recommendations) / Offline capability (Firestore's cache) / Scalable (paginated event loading). | Kotlin | 
| Event Detail View | Event Detail Dialog | Allows the user to see detailed information about a specific event by clicking on it from any list (Main Page or Search). | Modular and reusable component (dialog) that retrieves specific event data from the backend by its ID. | Kotlin and Flutter |
| Event Listing & Search | Search Tab | Displays a paginated list of all upcoming events and includes a search bar to filter them by name. | Scalable (loads events in pages to save memory and data) / Supports local search for instant results / Works offline with cached data. | Kotlin |
| Create a new Event | Create Event View  | Allows the user to create a new event with title, description, Sport, Skill level, Venue, Max participants, start and end time.  | Connected to Firestore for queries, does multiple logic checks before creating a new event. Has a cache for saving form data. | Flutter and Kotlin |
| Reserve an Event | Event Detail Slider | Allows the user to create a reservation to event or cancel it.  | Connected to Firestore for queries. Has a reactive view to changes | Flutter and Kotlin|

***

# 2. Business Questions
| **Business Question** | **Type** | **Rationale** | **By** |
|------------------------|-----------|----------------|---------|
| What are the most booked events? | Type 2 | Give the user information about the booked state of an event to help them make a choice. | Juan Camilo Ibáñez |
| Which are the most requested sports in a given area? | Type 4 | Useful for event planners and third parties (e.g., government agents) to promote popular activities. | Juan Camilo Beltrán |
| When does the user usually train (morning, afternoon, evening)? | Type 2 | To send reminders and recommendations at optimal times. | Juan David Valencia |
| Do users prefer viewing events on the map or through the event list? | Type 3  | To decide which interface view is more effective. | Lucía Castillo |
| Which sports are most likely to attract players with a pro skill level? | Type 2 | Give the user information about sports with higher skilled player engagement. | Pablo Méndez |


***

# 3. Eventual Connectivity Strategies
## Flutter
### Main View 
<img width="408" height="911" alt="image" src="https://github.com/user-attachments/assets/52b3f69e-3f0b-495d-bbfa-6c848bb41c22" />

While offline, a small banner is shown at the top of the screen indicating to the user there is no internet connection. Independently of the view selected in Main View, this banner is always shown.

<img width="410" height="905" alt="image" src="https://github.com/user-attachments/assets/d39cc298-e3e4-4f69-8374-c83c8d7df4af" />

When an internet connection is established, a top snack-bar is shown to inform the user they are back online. 

### Map View
<img width="408" height="911" alt="image" src="https://github.com/user-attachments/assets/5f7a4b64-d78d-43dc-bfca-6feb2faeff3b" />

Unfortunately, the Google Maps SDK for android does not offer any offline functionalities in Flutter, therefore it must be disabled to stop any errors from happening, like the location not being able to initialize. 

### Create Event 
<img width="409" height="893" alt="image" src="https://github.com/user-attachments/assets/772c94ea-9a4b-4744-a3f7-86a2411d5d89" />

A cache allows for the input in the forms to be saved, however it wasn't convenient to allow the user to create an event without connection, therefore this option is disabled when there is no connection. 

### View Profile 
<img width="409" height="886" alt="image" src="https://github.com/user-attachments/assets/6e84329f-d9b5-467b-bce5-0f43cfde26a7" />

View profile is accessible while offline, only as a read view. Once again, it isn't convenient to allow the user to update their profile while offline, so the option to update is disabled. 

### Update Profile 
<img width="406" height="829" alt="image" src="https://github.com/user-attachments/assets/fba09e8a-63b4-486d-8b82-9575839ec48f" />


If the user lost connection while already in the Update Profile view, the button to update profile is disabled until they regain connectivity. 

### Event Detail 
<img width="408" height="876" alt="image" src="https://github.com/user-attachments/assets/1c01c562-9fca-40c6-8e22-25cf5b6d45d3" />

While there is no connection, the user can read event details but cannot make a reservation.

### Login and Register
![Imagen de WhatsApp 2025-11-01 a las 03 13 46_8d45bc9f](https://github.com/user-attachments/assets/fe7765f3-fd99-428d-97cd-a8b66de7b67f)

If there's no connection the app doesnt allow the user to login or to register. If they try a pop up appears and stops them.

## Kotlin 
### Create Account

<img  alt="image" src="https://github.com/user-attachments/assets/ea8ed8d4-de9b-4ee6-97c1-c7e057392f77" />

<img  alt="image" src="https://github.com/user-attachments/assets/63e7edf6-a5ad-4ae0-b67c-0f16d8792997" />


When creating an account if the internet fails or if the phone is offline, the app still lets you go in to the main page but the format is temporarly saved so that as soon as the device gets connection again the new account format is uploaded to firebase.

### Edit Profile

<img  alt="image" src="https://github.com/user-attachments/assets/979a59bf-9120-42e7-be07-c7f3e0f14f6d" />

After editing profile, similar to the creat account functioning, it is stored until the device has connection again to update de respective firebase collection with the changes.


### Search Tab

![Imagen de WhatsApp 2025-10-30 a las 23 59 12_d73a83e7](https://github.com/user-attachments/assets/a64fe365-5abf-4406-a322-1c53bd6df496)

Firestore's built-in caching mechanism to provide offline capabilities. This is an automatic, cache-first strategy where:<br>
1.Online: Event data fetched from Firestore is automatically stored in a local cache on the device.
<br>2.Offline: If the device loses connectivity, the app transparently serves the data from this local cache, ensuring the user can still view previously loaded events.<br>
* This functionality is capped to a max of 25 displayed events to keep the memory of running out and displaying the information faster on offline contexts.

### Main (Map View)

![Imagen de WhatsApp 2025-11-01 a las 02 04 32_17e1cc8c](https://github.com/user-attachments/assets/482c9f23-e9b3-4a88-847c-40b8f7af8c97)
![Imagen de WhatsApp 2025-11-01 a las 02 04 32_182576e3](https://github.com/user-attachments/assets/835332c1-fb86-4675-bdd5-f12c29da3ba5)
![Imagen de WhatsApp 2025-11-01 a las 02 04 31_268df884](https://github.com/user-attachments/assets/fa55e42e-306c-46f8-b89c-8a41c4ecd626)

The first strategy centers around the EventRepository, which manages both online and offline data access. When the device is connected to the internet, the repository retrieves the latest events from the network, caches them locally, and returns a Success result. If the device is offline, it retrieves the most recently cached data instead, marking the result as Stale. This approach allows the app to remain functional even without an active connection, maintaining user access to previously loaded information.

The MainViewModel processes these results and distinguishes between fresh and stale data. When stale data is received, it is treated as a valid state rather than an error and passed to the MainFragment within a MainUiState.Stale object. This ensures that the user interface can display relevant data while transparently indicating that the information may not be up to date.

In the MainFragment, the app enhances user experience by combining functionality with clear feedback. Cached events are displayed on the map, avoiding empty screens or errors, and a Snackbar informs the user that they are viewing “offline data.” The Snackbar also includes a “Retry” button, allowing users to manually refresh once connectivity is restored.

Finally, to improve performance and resource efficiency, the app includes logic within enableMyLocation() to prevent unnecessary reloads. It checks whether data already exists in the ViewModel before making any new network requests. This avoids redundant API calls during actions like screen rotations, saving bandwidth and battery while ensuring a faster, smoother experience.
***

# 4. Local storage strategies

<img width="540" height="1200" alt="image" src="https://github.com/user-attachments/assets/52fb3de9-b21b-4566-963b-6b782711bb10" />


We created a utility class whose only job is to handle image files. When saveProfileImage is called, it takes the Bitmap (from the gallery), compresses it to 75% quality as a JPEG, and saves it, managing the app's total storage footprint. The function saves the file using the user's ID as the name. When the user selects a new photo, the saveProfileImage function automatically overwrites the old file. This ensures you are only ever storing one image per user, preventing junk files from building up. The loadProfileImage function looks for that specific userId.jpg file and decodes it back into a Bitmap to be displayed.

### Flutter 

No local storage strategies were implemented for flutter. 

***

# 4. Multi-threading strategies

### Kotlin

Sport Link's search feature implements multi-threading using Kotlin Coroutines integrated with the Android Architecture Components. When the user navigates to the search screen, a request to fetch events is launched within the viewModelScope. This automatically moves the time-consuming network operation off the main UI thread, preventing the interface from freezing. The suspend function in our EventServiceAdapter then uses await() from the firebase-firestore-ktx library to asynchronously query the database without blocking any threads. Once the data is retrieved, LiveData safely posts the results back to the main thread, where the UI is updated to display the list of events. This ensures a responsive user experience by handling all data fetching and processing in the background.

### Flutter

In Flutter, multithreading strategies primarily relied on the use of Futures and Streams. All database queries utilized asynchronous Futures to await responses from Firestore. Specifically, a Future with a handler was implemented in the Profile View to allow users to view certain profile details while their upcoming and posted events were still loading, a process that involves multiple queries and can take additional time. Additionally, three Streams were implemented: one to listen for authentication state changes, another to monitor connectivity changes, and a third to track position updates in the Map View.



***

# 4. Caching strategy
### Kotlin
Our image caching strategy is based on the integration of Glide, a widely adopted and powerful image loading and caching library for Android. This choice was made because Glide provides a robust, out-of-the-box solution that eliminates the need for manual cache management. Glide implements a multi-level caching system, combining a fast in-memory cache for instant access to recently viewed images and a persistent disk cache that minimizes redundant network requests across application sessions. This architecture significantly improves performance and reduces data consumption.

Additionally, Glide is lifecycle-aware, meaning it automatically manages image loading based on the UI component’s state. This prevents memory leaks, optimizes resource usage, and ensures consistent performance even under heavy workloads. Overall, this strategy enables us to deliver a smooth and responsive user experience with minimal boilerplate code, making Glide an efficient and reliable solution for image caching within our application.

### Flutter

In Flutter, caching strategies included the use of the flutter_cache_manager and cached_network_image packages. The CacheManager was utilized in the Create Event ViewModel to maintain a cache of the current forms. This ensures that if an event is not created immediately, the data is preserved for future submission. The CachedNetworkImage package was employed in the View Profile ViewModel to cache the user's profile image. Additionally, Firestore caching was enabled by setting persistence to on; however, despite this caching mechanism, Firestore’s synchronization behavior still results in slow query performance.
***

# 5. Ethics Video
https://uniandes-my.sharepoint.com/:v:/r/personal/jc_beltrang1_uniandes_edu_co/Documents/V%C3%ADdeos/Clipchamp/Proyecto%20de%20v%C3%ADdeo%201/Exports/Ethic%20video%20S3%201.mp4?csf=1&web=1&e=CPJgk0