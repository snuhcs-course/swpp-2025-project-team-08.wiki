# 1. Document Revision History
| Version |     Date    | Description |
|:-------:|:-----------:|:-----------:|
| 1.0.0   | 03 Oct 2025 | First Draft |
| 1.1.0   | 04 Oct 2025 | Fill the basic design documents  |
| 1.1.1   | 05 Oct 2025 | Add Pictures and details         |
| 2.1.0   | 19 Oct 2025 | Fix Backend Class Diagram/DB Model|
| 3.1.0   | 02 Nov 2025 | Fix Testing Plan, Update System Architecture, Add Data Pipeline Class Diagram |
| 4.0.0   | 16 Nov 2025 | Fix Architecture, Class Diagram |
| 5.0.0   | 30 Nov 2025 | Update BE/Data Pipeline Class Diagram, DB Diagram, Recommendation Algorithm |




# 2. System Design
## 2.1. System Architecture

<img width="100%" height="auto" alt="System Architecture" src="https://github.com/user-attachments/assets/7b6b93c3-dcd3-4706-9035-7bd789cee094" />



## 2.2. Class Diagrams and Data Models
### 2.2.1. Android Class Diagram

<img style="max-width: 100%; height: auto;" alt="frontend_class_diagram drawio" src="https://github.com/user-attachments/assets/66ecd509-bf90-4667-8f43-c4f34abf198c" />


The frontend class diagram consists of mainly three kind of classes.

- Activity: MainActivity is the startpoint of the app. It is responsible for redirecting to AppNavHos which navigates to all pages.

- View Models: There are ViewmMdels containing functions and UiStates connecting API and views (Screens). Route connects ViewModels and Views, and Repository connects API and ViewModels. These ViewModels handle and send almost every logics and states for each Views.

- Composables: There are various composables rendering corresponding pages layouts. (diagram blocks with @Composable tag)

### 2.2.2. Backend Class Diagram
The presented class diagram illustrates the architecture for customized program recommendation services, and the core is comprised of two independent primary entities, User and Program. The User class vectorizes and stores user preferences, including personal information and economic eligibility requirements (household_income, birth_date), as well as preference_embedding, and the Program class details the application period, operating entity, and detailed eligibility criteria (eligibility_min_income, eligibility_max_age) and provides the data needed for AI matching, including embedding of program content. These two classes are connected in a many-to-many relationship through a connection class called Bookmark and ProgramLike, which records the user's explicit interests, which supports a highly personalized matching system that collects user behavior data, compares user qualifications and program criteria, and simultaneously performs embedding-based similarity recommendations.

<img style="max-width: 100%; height: auto;" alt="classDiagram drawio" src="https://github.com/user-attachments/assets/7c6e73d4-5ca0-410a-a4ac-8453a7736720" />

### 2.2.3. Data Pipeline Class Diagram

<img style="max-width: 100%; height: auto;" alt="data-pipeline" src="https://github.com/user-attachments/assets/ac22b20c-64ba-4c07-b5c8-a28705e43db2" />



The data pipeline class diagram consists of mainly three kind of classes.

- Loader: Fetches raw data (HTML/JSON) from government websites and APIs.

- Vectorizer: Converts content into embedding vectors.

- PostgresManager: Saves data to the PostgreSQL database.




### 2.2.4. DB Model
**DB Schema**

<img style="max-width: 100%; height: auto;" alt="itdadbdiagram" src="https://github.com/user-attachments/assets/f7342d87-6144-48d1-843a-597acb6b79e7" />

- The program_example is for the initial user preference.
- The feed_cache is the programs' recommendation order for a user.
- postcode_mapping is for the User-Program address matching.

## 2.3. Recommendation Algorithm

We designed the following recommendation algorithm during Iteration 4. The implementation is not yet complete and is scheduled to be finished in the next iteration.

### Overall Recommendation Process

<img width="100%" height="auto" alt="recommendation-1" src="https://github.com/user-attachments/assets/7d049280-c0fa-48aa-a80b-375460c15751" />

<img width="100%" height="auto" alt="recommendation-2" src="https://github.com/user-attachments/assets/1b774a22-d048-45b2-ad18-179be5b3362e" />

### Stage 1: Candidate Generation

1.  A **"User x Program" Two-Tower Model** is used to perform an initial ranking.
2.  This stage filters the entire list down to the **Top 500** most relevant programs for the user.

### Stage2: Re-ranking (Detailed Scoring)

1.  **Parallel Scoring:** The 800 programs are evaluated by three separate Two-Tower Models based on specific user interactions:
    * **"Liked" Program x Program:** Generates score **L**
    * **"Bookmarked" Program x Program:** Generates score **B**
    * **"See Less" Program x Program:** Generates score **S**

2.  **Metric Calculation:** A final score (Metric) is calculated for each program using a weighted formula. This formula combines the new scores (L, B, S) with the original score from Stage 1 (U):

    `Metric = w_l*L + w_b*B + w_u*U - w_s*S`

3.  **Final Selection:** The 800 programs are ordered by this final metric, and the **Top 500 Ordered Programs** are selected as the final recommendation list.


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

The following 5 user stories have been selected for User Acceptance Testing (UAT). These user stories are defined in detail in our [Requirements & Specifications](https://github.com/snuhcs-course/swpp-2025-project-team-08/wiki/Requirements-&-Specifications#51-user-stories) document.

**Selected User Stories for UAT:**

1. User Story 5.1.1: Registration and Onboarding
    - New users can easily complete the entire onboarding process from sign-up to automatic login. The process includes account creation, entering personal information (name, birth date, gender, address, marital status, education level, household size, income, employment status), completing a preference survey where users select tags relevant to their situation (such as living alone, dementia, diabetes, basic livelihood recipient), and going through an interactive onboarding tutorial that teaches app usage. Upon completion, users are automatically logged in and navigated to the main page where they can immediately access personalized policy recommendations.
2. User Story 5.1.2: Personalized Policy Recommendation
    - Users can view a personalized feed of welfare policies tailored to their profile on the main page. The system displays recommended policies based on the user's personal information and preferences. Users can browse policies across multiple categories including All, Poverty Relief, Health/Medical, Care/Nursing, Dementia-related, Employment/Jobs, Social/Leisure Activities, Housing Support, and Other. By selecting different categories, users can filter the policy feed to focus on specific areas of interest, enabling them to quickly find relevant benefits.
3. User Story 5.1.3: Policy Details and AI Summary
    - When users tap on a policy card from the feed, they are taken to a detailed policy page that presents information in an accessible format. The page features an AI-generated core summary at the top that distills complex policy documents into easy-to-understand key points, specifically designed for elderly users who may struggle with administrative terminology. Below the summary, users can access well-organized detailed information including eligibility requirements, application methods, deadlines, and benefit amounts, all presented with clear visual hierarchy and large, readable fonts.
4. User Story 5.1.4: Keyword Search and Result Sorting
    - Users can actively search for specific welfare policies using the search functionality. The search page provides recommended keyword chips (such as "health," "care," "dementia," "employment," "welfare center," "housing") for quick access to common searches. Users can either tap these chips or enter their own keywords into the search bar. Search results are displayed in a list format and can be sorted by either relevance (matching score) or recency (newest policies first), allowing users to find the most appropriate or most up-to-date policies based on their needs.
5. User Story 5.1.5: Bookmark Management
    - Users can save policies of interest for future reference by tapping the bookmark icon on any policy detail page. Bookmarked policies are collected in a dedicated bookmark screen where users can review all their saved policies in one place. This feature enables users to compare multiple policies, keep track of benefits they want to apply for, and easily return to policies they've previously viewed without having to search again. Users can remove bookmarks by tapping the bookmark icon again when viewing a bookmarked policy.

For detailed acceptance criteria with Given-When-Then scenarios, please refer to the respective sections in the [Requirements & Specifications](https://github.com/snuhcs-course/swpp-2025-project-team-08/wiki/Requirements-&-Specifications#51-user-stories) document.


### 3.3 Testing Result

- Frontend

| Test Type   | Scope                                                                                                                                                                                                                                                                                                                        | Description                                                      |
|--|------|-------------|
|    Unit Test    | Screen-specific ViewModels: state reducers, input validation, mapping/parsing, side-effect triggers, error/loading states, navigation intents. | We unit-test by decomposing each screen’s ViewModel into granular responsibilities and verifying each behavior with mocked repositories and coroutine test utilities.             |
| Integration Test | Verify ViewModel↔Repository interactions, correct API mapping and error propagation, state→UI rendering, navigation intents, and caching/retry behavior.                                                                                                                                                                      | Run with real/fake repositories and mocked network cases (success/failure/latency) to assert UiState transitions, UI behavior, side effects, and navigation outcomes. |
  - Frontend Unit Test Result 
<img width="1043" height="125" alt="image" src="https://github.com/user-attachments/assets/5d7f0a7e-6390-4784-8063-c4d566e0feec" />
<img width="1043" height="100" alt="image" src="https://github.com/user-attachments/assets/7a52105d-4eec-4417-bec7-8604f7e2e952" />
<img width="1043" height="119" alt="image" src="https://github.com/user-attachments/assets/2c410d0d-dfa3-4fd1-a596-c1365da8808a" />
<img width="1043" height="119" alt="image" src="https://github.com/user-attachments/assets/26c267fd-6e39-42f5-bbdb-9711566f12c5" />
<img width="1043" height="457" alt="image" src="https://github.com/user-attachments/assets/082d6a5e-96a0-4989-9620-0155a6cc8461" />
<img width="1043" height="123" alt="image" src="https://github.com/user-attachments/assets/15a5548b-e7e0-4515-9c62-d87991974ac0" />
<img width="1043" height="175" alt="image" src="https://github.com/user-attachments/assets/ddb9e3b4-7217-499b-bbf1-658d9dd6aa75" />
<img width="1043" height="148" alt="image" src="https://github.com/user-attachments/assets/24fc2ad0-af11-4b46-888b-361796ad7c0d" />


  - Frontend Integration Test Result
<img width="722" height="271" alt="image" src="https://github.com/user-attachments/assets/da8e6bfa-fb00-436e-b210-336e7ae4bc10" />


- Backend

| Test Type   | Scope | Description       |
|--|--------|------------|
|    Unit Test    | Service Layer Logic (e.g., Password hashing/verification, User creation/update, Custom validation logic) | Verify individual service methods using mocked repository/external components to isolate and test specific business rules and exceptions (SignUpEmailConflictException, LogInInvalidPasswordException, etc.). |
| Integration Test | Controller/API Endpoints (Authentication, Profile: /api/v1/auth/signup, /api/v1/my-profile, etc.) | Use MockMvc to simulate end-to-end HTTP requests. Assert correct HTTP status codes (200 OK, 400 Bad Request, 409 Conflict, etc.), response schema, and persistent state changes (user creation, profile update). |
  - Backend Test Result(11/30) <img style="max-width: 100%; height: auto;" alt="test coverage" src="https://github.com/user-attachments/assets/f9d0728e-be3c-44ec-af86-afba6c69f499" />


