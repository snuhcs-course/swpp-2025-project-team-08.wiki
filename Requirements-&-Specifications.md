# 1. Document Revision History

| Version |     Date    | Description |
|:-------:|:-----------:|:-----------:|
| 1.0.0   | 23 Sep 2025 | First Draft |
| 1.1.0   | 04 Oct 2025 | Fill the basic requirements & specs of the project            |
| 1.1.1   | 05 Oct 2025 | Add details and complete the low-fidelity docs |
| 1.1.2   | 19 Oct 2025 | Add detail metrics and values to Non-functional Requirements &<br> Add more error handling cases to User Interface Requirements |
| 1.1.3   | 15 Nov 2025 | Delete user story about deprecated old plan |
| 1.2.0   | 15 Nov 2025 | Focus target customers on elderly welfare |

# 2. Project Abstract

A significant portion of government support policy budgets often fails to reach **the elderly population** due to complex application procedures and fragmented information across various government sites. **Senior users** frequently miss out on available benefits because they have low digital literacy and find it difficult to understand complex administrative procedures.

To solve this problem, **'잇다'** is developing a service that helps **seniors** and their families easily and conveniently find and utilize support policies tailored specifically to them. With **large fonts and intuitive UI** designed for the elderly, we use a ReAct-based LLM approach to **summarize only the core content of complex policy documents in an easy-to-understand manner**. Based on user-provided data (age, health status, residency, etc.), the system provides personalized policy recommendations and supports keyword search. This creates a virtuous cycle where the government increases the actual utilization rate of policies and seniors do not miss out on the welfare benefits they need, ultimately eliminating welfare blind spots and contributing to improving the quality of life in an aging society.

# 3. Customer

The target customers of '잇다' are **seniors aged 65 and above** and **family members and caregivers who care for the elderly**.

### **Direct Users (Seniors):**

- Elderly people with low accessibility to information about government welfare benefits
- Those unfamiliar with digital devices who find it difficult to navigate complex websites
- Those who struggle to understand policy content due to small fonts and complex administrative terminology
- Those requiring special support such as seniors living alone, dementia patients, and those with chronic diseases

### **Indirect Users (Family/Caregivers):**

- Adult children who want to find welfare benefits on behalf of their parents or grandparents
- Professionals in elderly care such as nursing facility workers and social workers

They need various elderly welfare policies such as health checkups, care services, senior employment, and housing support, but often miss out on benefits due to lack of information accessibility and understanding.

# 4. Competitive Landscape

There are two market competitors: 'Government24' and 'Wello'.
However, our service **'잇다'** can be sharply differentiated by its outstanding personalization and user convenience.

Although both existing services include personalized recommendation features, **'잇다'** offers a higher standard by **superior recommendation accuracy and effectiveness in policy matching**.

By offering user-friendly UX/UI and eliminating redundant features, processes, and data, we enable users to concentrate solely on the necessary and correct policy information. Our use of the ReAct-based LLM ensures real-time data updates, and through **AI-based core policy summarization technology**, we help users easily understand complex policy documents.

|                                      | 정부24 | Wello | 잇다 |
|:------------------------------------:|:------:|:-----:|:----:|
| Personalized Recommendation          | O      | O     | O    |
| Intuitive UX/UI                      | X      | O     | O    |
| AI-based Core Policy Summarization   | X      | X     | O    |
| ReAct-based LLM for Unified Crawling | X      | X     | O    |
| Real-time Updates                    | X      | X     | O    |

# 5. Functional Requirements

## **5.1 User Stories**

### **5.1.1 Registration and Onboarding**

**User Story:**

- **As a** senior user,
- **I want** to easily sign up, enter my personal information, and learn how to use the app,
- **So that** I can receive welfare policy recommendations tailored to me.

**Acceptance Criteria:**

- **Scenario:** New user completes registration and onboarding
    - **Given:** A user launches the app for the first time
    - **When:** The user completes sign-up → personal information input → preference survey → onboarding tutorial
    - **Then:** The user is automatically logged in and navigated to the main page.


### **5.1.2 Personalized Policy Recommendation**

**User Story:**

- **As a** senior looking for welfare benefits,
- **I want** to view personalized welfare policies on the main page and filter them by category,
- **So that** I can quickly find the policies I need.

**Acceptance Criteria:**

- **Scenario:** User views recommended policies on the main feed
    - **Given:** A user is logged in and on the main page
    - **When:** The user views the main page
    - **Then:** A list of personalized recommended policies is displayed, and the user can filter them by category (All, Poverty Relief, Health/Medical, Care/Nursing, Dementia-related, Employment/Jobs, Social/Leisure Activities, Housing Support, Other).


### **5.1.3 Policy Details and AI Summary**

**User Story:**

- **As a** user who finds complex policy documents difficult to understand,
- **I want** to view AI-generated core summaries and well-organized detailed information on the policy detail page,
- **So that** I can easily understand the policy and determine my eligibility.

**Acceptance Criteria:**

- **Scenario:** User views AI summary and detailed information on the policy detail page
    - **Given:** A user is interested in a specific policy from the policy feed
    - **When:** The user taps on a policy card
    - **Then:** An AI-generated core summary is displayed along with well-organized detailed information including eligibility requirements, application methods, and deadlines.

### **5.1.4 Keyword Search and Result Sorting**

**User Story:**

- **As a** user looking for specific welfare benefits,
- **I want** to search for policies by entering keywords and sort results by relevance or recency,
- **So that** I can quickly find the information I need.

**Acceptance Criteria:**

- **Scenario:** User searches for policies by keyword and sorts results
    - **Given:** A user is on the search page
    - **When:** The user selects a recommended keyword chip or enters a keyword in the search bar and searches
    - **Then:** A list of relevant policies is displayed, sorted by relevance or recency.


### **5.1.5 Bookmark Management**

**User Story:**

- **As a** user who wants to compare multiple policies,
- **I want** to bookmark policies of interest and view them later,
- **So that** I can revisit and compare them when needed.

**Acceptance Criteria:**

- **Scenario:** User bookmarks policies and views the bookmark list
    - **Given:** A user is on a policy detail page
    - **When:** The user taps the bookmark icon
    - **Then:** The policy is saved to the bookmark list and can be viewed on the bookmark screen.

### **5.1.6 Accessibility Settings**

**User Story:**

- **As a** senior user with poor vision,
- **I want** to adjust font size and enable dark mode on the profile page,
- **So that** I can use the app in a comfortable environment for my eyes.

**Acceptance Criteria:**

- **Scenario:** User changes accessibility settings
    - **Given:** A user is in the settings menu on the profile page
    - **When:** The user changes font size or dark mode settings
    - **Then:** The changes are immediately applied throughout the entire app.

# 6. Non-functional Requirements
No. | Requirement | Details with Metric & Target Value
-- | -- | --
1 | Information Reliability & Accuracy | Data Synchronization Interval: Policy information must be reflected in the system within $1$ hour of being updated in official government sources.   Data Accuracy: The policy information discrepancy rate must be less than $0.05\%$.
2 | Intuitive User Interface (Usability) | Key Task Completion Time: Novice users must be able to find and understand a personalized policy within $90$ seconds of installing the app.   LLM Response Latency: The response latency for the LLM-based summarization feature must be under $2$ seconds.
3 | Accessibility | Font Size Adjustment: Users must be able to freely adjust their preferred font size in the app settings, with changes immediately reflected throughout the entire app.<br>Dark Mode Support: Dark mode must be provided for users with poor vision, and settings changes must be applied immediately.
4 | Security & Data Protection | As the service handles highly sensitive personal information, security is a critical requirement. All sensitive user data stored across servers will be protected with encryption, while JWT token-based access control will be enforced to safeguard all sensitive API endpoints. $100\%$ of sensitive API calls must pass JWT token validation, with a validation time of $100$ milliseconds or less.
5 | Performance & Response Speed | Feed Loading Latency: The personalized policy feed must fully load within $1.5$ seconds for $95\%$ of user requests.

# 7. User Interface Requirements
### 7.1 잇다 overall interface
<img style="max-width: 100%; height: auto;" alt="image" src="https://github.com/user-attachments/assets/13c83011-ffd3-486b-91d4-1213828b8e93" />

### 7.2 Error handling at auth

#### 7.2.1 Login
<img src="https://github.com/user-attachments/assets/e96b171d-78cb-4961-9c22-61522e8ad613" width="720" />

#### 7.2.2 Reset Password
<img src="https://github.com/user-attachments/assets/d8825d9f-0717-4bd8-88b8-2a7a34638cac" width="520" />

#### 7.2.3 SignUp
<img src="https://github.com/user-attachments/assets/34b32b5e-1529-40a1-8a19-c7ab46516ec2" width="520" />



[proto link](
https://www.figma.com/proto/0VnjG6uwgqlo9pvtwLUAZw/%EC%9E%87%EB%8B%A4---SWPP-Team-08?node-id=68-2805&p=f&t=BSIXPTbvcN20Uthf-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1)