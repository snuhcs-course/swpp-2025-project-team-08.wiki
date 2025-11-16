# 1. Document Revision History
| Version |     Date    | Description |
|:-------:|:-----------:|:-----------:|
| 1.0.0   | 03 Oct 2025 | First Draft |
| 1.1.0   | 04 Oct 2025 | Fill the basic design documents  |
| 1.1.1   | 05 Oct 2025 | Add Pictures and details         |
| 2.1.0   | 19 Oct 2025 | Fix Backend Class Diagram/DB Model|
| 3.1.0   | 02 Nov 2025 | Fix Testing Plan, Update System Architecture, Add Data Pipeline Class Diagram |



# 2. System Design
## 2.1. System Architecture

<img width="100%" height="auto" alt="Screenshot 2025-10-05 at 3 15 47 PM" src="https://github.com/user-attachments/assets/27bdbcb9-41bb-445b-9f8d-113bf905575b" />


## 2.2. Class Diagrams and Data Models
### 2.2.1. Android Class Diagram

<img style="max-width: 100%; height: auto;" alt="UML class (1)" src="https://github.com/user-attachments/assets/1d7430a5-0620-4b33-ab3b-7d616b8a0871" />

The frontend class diagram consists of mainly three kind of classes.

- Activity: MainActivity is the main screen of the app. It is responsible for redirecting to login page or showing all pages.

- View Models: There are two view models in our app, which are MainViewModel and AuthViewModel. These view models handle all logic for every pages / auth logic for each.

- Composables: There are various composables rendering corresponding pages layouts. (diagram blocks with @Composable tag)

### 2.2.2. Backend Class Diagram
The presented class diagram illustrates the architecture for customized program recommendation services, and the core is comprised of two independent primary entities, User and Program. The User class vectorizes and stores user preferences, including personal information and economic eligibility requirements (household_income, birth_date), as well as preference_embedding, and the Program class details the application period, operating entity, and detailed eligibility criteria (eligibility_min_income, eligibility_max_age) and provides the data needed for AI matching, including embedding of program content. These two classes are connected in a many-to-many relationship through a connection class called Bookmark and ProgramLike, which records the user's explicit interests, which supports a highly personalized matching system that collects user behavior data, compares user qualifications and program criteria, and simultaneously performs embedding-based similarity recommendations.

<img style="max-width: 100%; height: auto;" alt="diagram" src="https://github.com/user-attachments/assets/1245db7c-4cc1-4f83-a7b8-eecc2b0116e7" />

### 2.2.3. Data Pipeline Class Diagram

<img style="max-width: 100%; height: auto;" alt="Data Pipeline Diagram drawio-2" src="https://github.com/user-attachments/assets/f070ceec-27cb-492b-9e9d-d138133acba9" />

The data pipeline class diagram consists of mainly three kind of classes.

- Loader: Fetches raw data (HTML/JSON) from government websites and APIs.

- Vectorizer: Converts content into embedding vectors.

- PostgresManager: Saves data to the PostgreSQL database.




### 2.2.4. DB Model
**DB Schema**

<img style="max-width: 100%; height: auto;" alt="dbdiagram" src="https://github.com/user-attachments/assets/d1bc8f31-51df-4513-8888-ad696bf01f33" />

- The program_example is for the initial user preference.

# 3. Testing Plan
- Our testing strategy for '잇다' is designed to validate both the technical architecture and the core business value: providing reliable, highly personalized policy information. We focus on ensuring the robustness of our MVVM architecture on the frontend and the performance of our API services on the backend.

### 3.1. Unit Testing & Integration Testing

- The objective is to validate that each software unit performs as designed and that different modules work correctly together, particularly the data flow between the UI layer and the backend.

- Who: The coder responsible for each feature/page writes its tests. Frontend test code is reviewed by the frontend team, and backend test code is reviewed by the backend team.

- When:
  - Frontend: Run the full test suite locally before every commit.
  - Backend: Run at ci for every push/pr.

| Target                       | Framework & Tools        | Objective & Scope                                                                                                                                                                                                                                                                                                                     | Coverage Goal                                                      |
|--|------|------|------------|
| Frontend (Android App)       | JUnit 4, MockK, Espresso | To validate the business logic within the ViewModel layer. Integration tests will verify the crucial interactions between ViewModels and the Repository, ensuring correct API communication and robust data flow throughout the app. Scope includes visibility, operations, and contents of UI elements like buttons and text fields. | >85% (Focus on critical ViewModel logic and data flow)              |
| Backend (Spring Boot/Kotlin) | Spring Boot Test, JUnit 5, MockMvc                                                                                                                                                                        | To validate API endpoints and the core business logic within the Service layer. Integration tests will verify authentication, profile management, and essential data operations, ensuring secure and reliable service delivery. | >80% (Focus on critical authentication, profile logic, and all service layer transactions.)


### 3.2 Acceptance Testing

- Acceptance testing will use the defined User Stories and Acceptance Criteria to confirm that the system meets the functional requirements from a user perspective.

| Functional Area (User Story) | Key Criteria to Validate                                                                                                                                                                                     |
|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Authentication               | Secure registration and login, automatic session management (JWT), and the process for recovering forgotten credentials.                                                                                     |
| User Profile                 | Enforcing required initial profile completion, successful viewing and editing of personal information (e.g., age, income, occupation), and the effective exclusion of policies based on designated keywords. |
| Policy Recommendation        | Display of a personalized and categorized feed based on the user's comprehensive profile. Validation of navigation to the detailed policy page and the ability to bookmark policies.                         |
| Policy Search                | Successful search initiation via keyword, presentation of structured results (title, summary, tags), navigation to the detail page, and maintaining the previous search results upon returning.              |
| Notification                 | Timely receipt of push notifications for new matching policies or approaching application deadlines, and direct navigation to the policy detail page upon tapping the notification.                          |


### 3.3 Testing Result

- Frontend

| Test Type   | Scope                                                                                                                                                                                                                                                                                                                        | Description                                                      |
|--|------|-------------|
|    Unit Test    | Screen-specific ViewModels: state reducers, input validation, mapping/parsing, side-effect triggers, error/loading states, navigation intents. | We unit-test by decomposing each screen’s ViewModel into granular responsibilities and verifying each behavior with mocked repositories and coroutine test utilities.             |
| Integration Test | Verify ViewModel↔Repository interactions, correct API mapping and error propagation, state→UI rendering, navigation intents, and caching/retry behavior.                                                                                                                                                                      | Run with real/fake repositories and mocked network cases (success/failure/latency) to assert UiState transitions, UI behavior, side effects, and navigation outcomes. |

- Backend

| Test Type   | Scope | Description       |
|--|--------|------------|
|    Unit Test    | Service Layer Logic (e.g., Password hashing/verification, User creation/update, Custom validation logic) | Verify individual service methods using mocked repository/external components to isolate and test specific business rules and exceptions (SignUpEmailConflictException, LogInInvalidPasswordException, etc.). |
| Integration Test | Controller/API Endpoints (Authentication, Profile: /api/v1/auth/signup, /api/v1/my-profile, etc.) | Use MockMvc with a test database (@ActiveProfiles("test")) to simulate end-to-end HTTP requests. Assert correct HTTP status codes (200 OK, 400 Bad Request, 409 Conflict, etc.), response schema, and persistent state changes (user creation, profile update). |
  - Backend Test Result(11/16) <img style="max-width: 100%; height: auto;" alt="test coverage" src="https://github.com/user-attachments/assets/ba9f6790-0966-48aa-aec2-8a3cad0a0379" />


