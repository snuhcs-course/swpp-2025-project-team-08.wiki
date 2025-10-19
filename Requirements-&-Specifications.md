# 1. Document Revision History

| Version |     Date    | Description |
|:-------:|:-----------:|:-----------:|
| 1.0.0   | 23 Sep 2025 | First Draft |
| 1.1.0   | 04 Oct 2025 | Fill the basic requirements & specs of the project            |
| 1.1.1   | 05 Oct 2025 | Add details and complete the low-fidelity docs |
| 1.1.2   | 19 Oct 2025 | Add detail metrics and values to Non-functional Requirements &<br> Add more error handling cases to User Interface Requirements |

# 2. Project Abstract

A significant portion of government support policy budgets often fails to reach the public due to complex application procedures and fragmented information across various government sites. Individuals frequently miss out on available benefits because existing platforms lack true personalized recommendations and offer poor accessibility to the original, crucial policy documents.

To solve this problem, **'잇다'** is developing a service that helps individuals easily and conveniently find and utilize support policies tailored specifically to them. We use a ReAct-based LLM approach to unify and automate policy data crawling across all levels of government, creating a single, comprehensive source. Based on user-provided data (age, income, residency, etc.), the system provides personalized policy recommendations, supports keyword search, and simplifies complex government announcements. This includes clear guidance on application procedures and a direct link to the official application page, ultimately maximizing citizen convenience and utilization.

# 3. Customer

The target customers of '잇다' are all Korean citizens who wish to receive support through government policies but often miss opportunities because the scope of information they need to search is too broad. Regardless of age, gender, occupation, or income level, '잇다' provides personalized policy recommendations, helping individuals access sufficient support tailored to their needs.

# 4. Competitive Landscape

There is two market competitors. '정부24', and 'Wello'.
But unlike them, our service **'잇다'** can be sharply differentiated by its outstanding personalization and user convenience.

Although two existing services include personalized recommendation feature, **'잇다'** offers a higher standard - _**superior recommendation accuracy and effectiveness in policy matching**_.

By offering user-friendly UX/UI and eliminating redundant features, processes and data, we enable users to concentrate solely on the necessary and correct policy information.
Our use of the ReAct-based LLM ensures real-time data updates, providing users with a level of freshness and quality that significantly surpasses both competing services.

|                                      | 정부24 | Wello | 잇다 |
|:------------------------------------:|:------:|:-----:|:----:|
| Personalized Recommendation          | O      | O     | O    |
| Intuitive UX/UI                      | X      | O     | O    |
| Simplified Application Assistance    | X      | X     | O    |
| ReAct-based LLM for Unified Crawling | X      | X     | O    |
| Real-time Updates                    | X      | X     | O    |

# 5. Functional Requirements

## **5.1 User Stories**

### **5.1.1 Authentication**

- User Story

  - As a user, I want to securely manage my account by registering, logging in and out, recovering my credentials, and deleting my account, so that I have full control over my access and personal data on the '잇다' service.

- Acceptance Criteria

  - **Scenario: Successful registration and login**
    - **Given** a new user is on the welcome screen.
    - **When** the user enters valid credentials and taps "Register" button
    - **Then** the user's account is created, and they are automatically logged in.
  - **Scenario:  Automatic login**
    - **Given** the user has a valid, unexpired JWT stored locally from a previous session.
    - **When** the user launches the app.
    - **Then** the app uses the stored JWT to authenticate the session, and the user is granted access without re-entering their credentials.
  - **Scenario: Recovering forgotten login credentials**
    - **Given** a user is on the login screen.
    - **When** the user selects "Forgot Password?" and submits their registered email.
    - **Then** the user receives an email with instructions to reset their password.

### 5.1.2. User Profile

- User Story

  - As a user who wants relevant and personalized government policy recommendations, I can enter, view, and edit my personal profile information (like age, income, residency, and occupation) and also exclude specific keywords from the recommendation algorithm, so that I can receive a curated list of policies most relevant to my current needs and circumstances.

- Acceptance Criteria

  - **Scenario: Enter, Edit and View Profile**
    - **Given** I have successfully created an account
    - **When** I am first logged in
    - **Then** I am required to complete the personal information form to proceed.
    - **Given** I have successfully entered basic personal information after first log in and on the Profile/Personalization settings page
    - **When** I click and *edit profile* page
    - **Then** the system displays my saved personal information including name, age, gender, address, marital status, occupation, household size, and income, etc.
    - And **When** I **edit the personal informations and tap the ‘save changes’ button**
    - **Then** my profile is immediately updated, and the new information is used to generate my policy recommendations
  - **Scenario: Exclude Irrelevant Policies**
    - **Given** I am on the **Personalization settings - Exclude irrelevant policies** page
    - **When** I click the ‘x’ button on a keyword labels (e.g., "**agriculture**" or "**student loan**") into the **"Excluded Keywords"** field
    - **And When** I save the exclusion list
    - **Then** the recommendation algorithm immediately removes any policies containing the excluded keywords from my personalized recommendations
    - And **When** I view my policy recommendations
    - **Then** the displayed list is generated based on my **up-to-date personal information** and **does not contain policies with my excluded keywords**

### **5.1.3 Policy Recommendation**

- **User Story**

  - As a user who wants to easily discover relevant government support policies, I can view personalized and categorized policy recommendations based on my personal information, so that I can efficiently find policies that match my needs and take action on them.

- **Acceptance Criteria**

  - **Scenario: Personalized policy recommendation and interaction**
    - **Given** I have entered my personal information such as age, occupation, income, and residency in my profile
    - **When** I enter the main feed page
    - **Then** I see a personalized feed displaying recommended policies that match my profile
    - **And** the feed also provides categorized sections (e.g., Youth, Business, Housing) and a bookmarked section that allow me to browse both specific types of support and my saved policies.
    - And **When** I tap on a policy feed
    - **Then** I am redirected to a detailed policy page that clearly presents the eligibility, benefits, application procedures, and deadlines
    - And **When** I click a star button on the right-upper corner of a policy page I want to keep track of
    - **Then** I can bookmark it to my favorites list for later review

### **5.1.4 Policy Search**

- **User Story**

  - As a user looking for specific policies, I can search for policies using keywords and view the results in a structured list, so that I can quickly find and review policies relevant to my needs without browsing everything manually.

- **Acceptance Criteria**

  - **Scenario: Search and view policy which I want**
    - **Given** I am on the policy search page
    - **When** I have entered a valid keyword (e.g., "scholarship" or "small business support") and click the enter button
    - **Then** I redirect to the search page that displays a list of matching policies including each policy’s title, summary, eligibility tag, and application status
    - And **When** I tap on one of the listed policies
    - **Then** I am redirected to the detailed policy page
    - **And** the page clearly shows the eligibility criteria, benefits, application procedures, deadlines, and an official link to apply
    - And **When** I click back button
    - **Then** I return to the search results page with my previous keyword and results remained visible for continued browsing

### **5.1.5 Notification**

- **User Story**

  - As a user who doesn't want to miss important policies, I can receive notifications when new policies relevant to me are registered or when an application period is approaching, so that I can receive benefits in a timely manner without missing the deadline.

- **Acceptance Criteria**

  - **Scenario: Receive a notification for a new personalized policy and approaching deadlines**
    - **Given** I have completed my user profile and have notifications enabled in the app settings.
    - **When** a new policy matching my profile criteria is added to the system or its due date is approaching
    - **Then** I should receive a push notification on my device that includes the policy's title.
    - And **when** I tap the notification, the app should open directly to the detailed information page for that new policy.

# 6. Non-functional Requirements
No. | Requirement | Details with Metric & Target Value
-- | -- | --
1 | Information Reliability & Accuracy | Data Synchronization Interval: Policy information must be reflected in the system within $1$ hour of being updated in official government sources.   Data Accuracy: The policy information discrepancy rate must be less than $0.05\%$.
2 | Intuitive User Interface (Usability) | Key Task Completion Time: Novice users must be able to find and understand a personalized policy within $90$ seconds of installing the app.   LLM Response Latency: The response latency for the LLM-based summarization feature must be under $2$ seconds.
3 | Personalization Recommendation Accuracy | Application Conversion Rate: The proportion of 'Apply' button clicks relative to policy feed exposures must be $15\%$ or higher.   Top Recommendation Click-Through Rate (CTR): The CTR for the top $5$ recommended policies shown must be $40\%$ or higher.
4 | Security & Data Protection | As the service handles highly sensitive personal information, security is a critical requirement. All sensitive user data stored across servers will be protected with encryption, while JWT token-based access control will be enforced to safeguard all sensitive API endpoints. $100\%$ of sensitive API calls must pass JWT token validation, with a validation time of $100$ milliseconds or less.
5 | Performance & Response Speed | Feed Loading Latency: The personalized policy feed must fully load within $1.5$ seconds for $95\%$ of user requests.

# 7. User Interface Requirements
### 7.1 잇다 overall interface
<img style="max-width: 100%; height: auto;" alt="image" src="https://github.com/user-attachments/assets/b668fa40-d0eb-4c47-8f8e-107d461a38fb" />
### 7.2 Error handling at auth
- Login 
<img style="max-width: 70%; height: auto;" alt="image" src="https://github.com/user-attachments/assets/e96b171d-78cb-4961-9c22-61522e8ad613" />

- Reset Password
<img style="max-width: 70%; height: auto;" alt="image" src="https://github.com/user-attachments/assets/d8825d9f-0717-4bd8-88b8-2a7a34638cac" />

- SignUp
<img style="max-width: 70%; height: auto;" alt="image" src="https://github.com/user-attachments/assets/34b32b5e-1529-40a1-8a19-c7ab46516ec2" />


[proto link](
https://www.figma.com/proto/0VnjG6uwgqlo9pvtwLUAZw/%EC%9E%87%EB%8B%A4---SWPP-Team-08?node-id=68-2805&p=f&t=BSIXPTbvcN20Uthf-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1)