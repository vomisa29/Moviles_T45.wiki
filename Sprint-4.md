# 1. Implemented Features
| Feature | View | Description | Characteristics | Platform | 
| -------- | ------- | ------- | ------- | ------- | 
|View Created Events by user| Profile|The user can now visualize the events that the user has created| This feature is viewed in the section of posted events where it's shown the name and the sport of the event| Kotlin|
|Edit Created Events| EditEvent (new view)| The user can edit the name, description and sport of the events created that are in the profile | In this case to avoid problems between user and the usage of the edition tool, tha user cannot edit the time of the event or the amount of people|Kotlin|
||||||
||||||

***

# 2. Business Questions
| **Business Question** | **Type** | **Rationale** | **By** |
|------------------------|-----------|----------------|---------|
|  | 2 |  | Juan Camilo Ibáñez |
|  |  |  | Juan Camilo Beltrán |
|  |  |  | Juan David Valencia |
|  |  |  | Lucía Castillo |
|  |  |  | Pablo Méndez |


***

# 3. Value Proposition of the app

***

# 4. Eventual Connectivity Strategies

## Kotlin

###  Edit Posted Events

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/342965c8-68ee-4c29-94f1-65150dadcc3a" />

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/120dbbfc-c50b-49e1-b915-5fa5900a2c35" />

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/e3832ea9-e21b-4fa2-8714-414ad8d833de" />

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/9475f629-d800-40d8-86e3-f7b9d87fca0e" />



 If the internet fails or if the phone is offline, the app still lets you go in to the profile page after updating and event but the format is temporarly saved so that as soon as the device gets connection again the udated event is updated in firebase.

## Flutter

***

# 5. Local storage strategies

## Kotlin

We created a utility class whose only job is to handle image files. When saveProfileImage is called, it takes the Bitmap (from the gallery), compresses it to 75% quality as a JPEG, and saves it, managing the app's total storage footprint. The function saves the file using the user's ID as the name. When the user selects a new photo, the saveProfileImage function automatically overwrites the old file. This ensures you are only ever storing one image per user, preventing junk files from building up. The loadProfileImage function looks for that specific userId.jpg file and decodes it back into a Bitmap to be displayed.

## Flutter

No local storage strategies were implemented for flutter. 

***

# 6. Multi-threading strategies

## Kotlin

Sport Link's search feature implements multi-threading using Kotlin Coroutines integrated with the Android Architecture Components. When the user navigates to the search screen, a request to fetch events is launched within the viewModelScope. This automatically moves the time-consuming network operation off the main UI thread, preventing the interface from freezing. The suspend function in our EventServiceAdapter then uses await() from the firebase-firestore-ktx library to asynchronously query the database without blocking any threads. Once the data is retrieved, LiveData safely posts the results back to the main thread, where the UI is updated to display the list of events. This ensures a responsive user experience by handling all data fetching and processing in the background.

## Flutter

In Flutter, multithreading strategies primarily relied on the use of Futures and Streams. All database queries utilized asynchronous Futures to await responses from Firestore. Specifically, a Future with a handler was implemented in the Profile View to allow users to view certain profile details while their upcoming and posted events were still loading, a process that involves multiple queries and can take additional time. Additionally, three Streams were implemented: one to listen for authentication state changes, another to monitor connectivity changes, and a third to track position updates in the Map View.


***

# 7. Caching strategy

## Kotlin
Our image caching strategy is based on the integration of Glide, a widely adopted and powerful image loading and caching library for Android. This choice was made because Glide provides a robust, out-of-the-box solution that eliminates the need for manual cache management. Glide implements a multi-level caching system, combining a fast in-memory cache for instant access to recently viewed images and a persistent disk cache that minimizes redundant network requests across application sessions. This architecture significantly improves performance and reduces data consumption.

Additionally, Glide is lifecycle-aware, meaning it automatically manages image loading based on the UI component’s state. This prevents memory leaks, optimizes resource usage, and ensures consistent performance even under heavy workloads. Overall, this strategy enables us to deliver a smooth and responsive user experience with minimal boilerplate code, making Glide an efficient and reliable solution for image caching within our application.

## Flutter

In Flutter, caching strategies included the use of the flutter_cache_manager and cached_network_image packages. The CacheManager was utilized in the Create Event ViewModel to maintain a cache of the current forms. This ensures that if an event is not created immediately, the data is preserved for future submission. The CachedNetworkImage package was employed in the View Profile ViewModel to cache the user's profile image. Additionally, Firestore caching was enabled by setting persistence to on; however, despite this caching mechanism, Firestore’s synchronization behavior still results in slow query performance.

***

# 8. Micro-optimization strategies

## Kotlin

### Microoptimization: Resource Compression at the Source (Resource Compression)
**Pre-microoptimization (saving image at 100%)**

<img width="621" height="46" alt="image" src="https://github.com/user-attachments/assets/efdc6af9-7854-4aa8-863d-34f9fc09874e" />

<img width="916" height="462" alt="image" src="https://github.com/user-attachments/assets/018cddb8-255f-44a6-b9da-bbc031fb3d7a" />


**With Microoptimization (saving image at 75%)**

<img width="567" height="23" alt="image" src="https://github.com/user-attachments/assets/2daa1566-2820-4722-be5d-046c6ecc99ad" />

<img width="916" height="462" alt="image" src="https://github.com/user-attachments/assets/4932cad8-2f4d-4225-9f19-c11da2306aa5" />

When saving the image, we use bitmap.compress(Bitmap.CompressFormat.JPEG, 75, ...) instead of saving it at 100% quality or in PNG format. Significantly reduces the file size on disk (micro-optimization of storage) and speeds up read/write operations


## Flutter

***

# 9. Ethics Video
