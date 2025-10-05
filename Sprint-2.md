| Mini-Sprints | Page |
| -------- | ------- |
| MS6 | [[S2MS2]]    |
| MS7 | [[S2MS3]]    |
| MS8 | [[S2MS4]]    |

# 1. Business Questions
| Business Question | Type | Rationale | View | By |
| -------- | ------- | ------- | ------- | ------- |
| How long does it take to log into the app? | 1 | It helps identify potencial issues in the Login process. | Login | Pablo M |
| How many users book at least an event monthly? | 1 | It measures usage frequency and engagement. Pure telemetry, internal monitoring. | Event Detail (Reserve button) | Lucia Castillo |
| What is my average rating given by other players? | 2 | It helps the user see and evaluate its impact on booked and/or assisted matches. It is also a metric to define if a user should be punished. | Profile | Juan C. Ibáñez |
| How long does it take to Sign up into the app? | 1 | It helps to identify problems during the registrarion process  | Signup | Juan David Valencia |
|  |  |  |  |  |


***

# 2. Analytics Pipeline

<img alt="pipeline" src="https://github.com/user-attachments/assets/ff4e1d6f-4320-43fe-9677-f2483eefa255" />


***
# 3. Architectural Design

## 3.1 Flutter

## 3.2 kotlin

<img alt="diagrama6" src="https://github.com/user-attachments/assets/80ad8682-af09-4888-a529-b23dd2ae75e0" />

Para ver diagrama mejor: https://drive.google.com/file/d/1KbshvVc_n5HJcnQhMTnEWoxuztlfBrjn/view?usp=sharing

### Patterns used

| Patrón | Propósito Principal | Implementación Específica en el Proyecto |
|---|---|---|
| **MVVM (Arquitectónico)** | Separa la lógica de la UI (Vista) de la lógica de negocio (ViewModel), usando el Modelo para gestionar los datos. | La estructura completa del proyecto: **View**: Fragments y MainActivity. **ViewModel**: Clases ViewModel (ej. *SignupViewModel*). **Model**: Repositorios (*AuthRepository*, *EventRepository*) y las clases de datos (*User*, *Event*). |
| **Observer Pattern** | Permite que un objeto (el observador) se suscriba y sea notificado de los cambios de estado de otro objeto (el sujeto). | Los **Fragments** (observadores) usan el método *.observe()* en los objetos **LiveData** (sujetos) que son expuestos por los **ViewModels**. |
| **Repository Pattern** | Media entre el dominio y las capas de mapeo de datos, proveyendo una abstracción de la fuente de datos. | Las clases **AuthRepository** y **EventRepository** que centralizan y abstraen todo el acceso a los datos de Firebase (Auth y Firestore). |
| **Façade Pattern** | Proporciona una interfaz unificada y simplificada a un subsistema más complejo. | El **AuthRepository** actúa como una fachada que simplifica las complejas llamadas del SDK de Firebase en métodos simples y directos (ej. *createUserInAuth*, *signIn*). |

***
# 4. Implemented Features
| Feature | View | Description | Characteristics | Platform |
| -------- | ------- | ------- | ------- | ------- | 
| User autenthication | Login | Allows the user to login. | User Authentication | Flutter and Kotlin |  
| Nearby events | Main Page | Show nearby events based on user location. | Context-aware feature (sort based on user location) / Uses phone sensors (GPS) | Flutter and Kotlin |
| User profile tab (GET) | Profile page | Allows the user to consult its information (username, sports, rating, bio, booked events and posted events) | This feature directly connects to the backend to retrieve information about the logged user | Kotlin |
| User Registration  | SIgnup/Create Account | Allows user to create a user with email and password and then to create the account with username, prefered sports and description to then register it all in the database  | User Registration connected to Firebase | Kotlin |
|  |  |  |  |  |

***
# 5. Ethics Video