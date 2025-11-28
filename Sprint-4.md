# 1. Implemented Features
| Feature | View | Description | Characteristics | Platform | 
| -------- | ------- | ------- | ------- | ------- | 
|View Created Events by user| Profile|The user can now visualize the events that the user has created| This feature is viewed in the section of posted events where it's shown the name and the sport of the event| Kotlin| 
|Edit Created Events| EditEvent (new view)| The user can edit the name, description and sport of the events created that are in the profile | In this case to avoid problems between user and the usage of the edition tool, tha user cannot edit the time of the event or the amount of people|Kotlin| 
|View Booked Event Details| BookedEventDetail (new view)| The user can tap on an "upcoming" event from their profile to see its full details on a dedicated screen.| This view shows comprehensive information, including location, participant count, description, and provides the option to cancel the reservation. It fetches data from both the "events" and "venues" collections.| Kotlin|
|Cancel Booking| BookedEventDetail | The user can cancel their reservation for an event directly from the event's detail screen.| When a user cancels, the booking document is deleted, and the booked counter on the event document is atomically decremented, freeing up a spot for other users in real-time.| Kotlin| 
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

###  Search Tab

![Screenshot_20251127_203714_KotlinApp](https://github.com/user-attachments/assets/486c343e-c449-4d94-b7b0-45ea157472b7)

Usage of toasts that describe connection errors. This is related to a caching strategy implemented in the same view where it beggins consulting Internet, then cache, and finally brings up the error and doesn't show the "All Events" section.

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

<img width="1103" height="502" alt="Captura de pantalla 2025-11-27 214904" src="https://github.com/user-attachments/assets/ee3ef906-4d3b-4eaf-8f4d-c5ae86ac344b" />

The profiler shows the SimpleDateFormat constructor being called within the execution block of the LiveData observer. This indicates repeated object creation and subsequent garbage collection.

**After Optimization**

We moved the instantiation of the SimpleDateFormat objects to be class-level properties. This ensures they are created only once when the fragment is initialized and are then reused for all subsequent data updates.

<img alt="Captura de pantalla 2025-11-27 215025" src="https://github.com/user-attachments/assets/dcd61adf-97cf-449f-906b-d0522204deb5" />

**Profiler Analysis (After)**

<img alt="Captura de pantalla 2025-11-27 215159" src="https://github.com/user-attachments/assets/bbd58b02-09d7-4d5a-a224-3fd170be2a88" />

The profiler trace now shows that the SimpleDateFormat constructors are no longer called from within the observer block. The execution is cleaner and generates less memory "garbage," leading to a more efficient update cycle and reduced load on the Garbage Collector.

## Flutter

***

# 9. Ethics Video
