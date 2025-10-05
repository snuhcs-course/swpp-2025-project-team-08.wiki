# 1. Document Revision History

| Version |     Date    | Description |
|:-------:|:-----------:|:-----------:|
| 1.0.0   | 23 Sep 2025 | First Draft |
| 1.1.0   | 04 Oct 2025 | Fill the basic requirements & specs of the project            |
| 1.1.1   | 05 Oct 2025 | Add details and complete the low-fidelity docs |

# 2. Project Abstract

A significant portion of government support policy budgets often fails to reach the public due to complex application procedures and fragmented information across various government sites. Individuals frequently miss out on available benefits because existing platforms lack true personalized recommendations and offer poor accessibility to the original, crucial policy documents.

To solve this problem, **'잇다'** is developing a service that helps individuals easily and conveniently find and utilize support policies tailored specifically to them. We use a ReAct-based LLM approach to unify and automate policy data crawling across all levels of government, creating a single, comprehensive source. Based on user-provided data (age, income, residency, etc.), the system provides personalized policy recommendations, supports keyword search, and simplifies complex government announcements. This includes clear guidance on application procedures and a direct link to the official application page, ultimately maximizing citizen convenience and utilization.

# 3. Customer

The target customers of Itda are all Korean citizens who wish to receive support through government policies but often miss opportunities because the scope of information they need to search is too broad. Regardless of age, gender, occupation, or income level, Itda provides personalized policy recommendations, helping individuals access sufficient support tailored to their needs.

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

## 5.1 Use Cases

## **5.2 User Stories**

### **5.2.1 Authentication**

 **5.2.1.1 Register and Login with Email and Password**

- As a first-time user, I can register and log in with an email and password, so that I can use the '잇다' service with my new account.

 **5.2.1.2 Automatic Login**

- As a user who values convenience, I can log in automatically, so that I don’t have to log in again within a short period.

 **5.2.1.3 Logging Out**

- As a security-conscious user, I can log out of my 'It-da' account, so that I can protect my account when I'm not using the app.

 **5.2.1.4 Unregister**

- As a user who wants to leave the service, I can delete my 'It-da' account, so that I can ensure all my data on 'It-da' is deleted.

 **5.2.1.5 ID/Password Recovery**

- As a user who has forgotten my login credentials, I can retrieve my ID by entering my email, and I can reset my password by entering my ID and email, so that I can regain access to my account.

### **5.2.2 User Profile**

 **5.2.2.1 Enter Personalized Information**

- As a user who wants personalized policy recommendations, I can enter and edit my personal information such as age, income, residency, and occupation, so that I can receive recommendations for policies that are most relevant to me.

 **5.2.2.2 View Profile Information**

- As a user, I can view my saved personal information (e.g., name, age, gender, address, marital status, occupation, household size, and income) on my profile page, so that I can confirm the details used for generating personalized policy recommendations.

 **5.2.2.3 Edit Profile Information**

- As a user, I can update my personal information through the “Edit Personal Info” page, so that I can keep my profile up-to-date and ensure my policy recommendations remain accurate.

 **5.2.2.4 Manage Profile Settings**

- As a user, I can adjust settings related to my profile (e.g., notification preferences, dark mode, and account settings), so that I can personalize my experience and control how I receive updates.

 **5.2.2.5 Check Notifications**

- As a user, I can check announcements and app operation policies in the Notification page, so that I stay informed about important updates regarding the service.

 **5.2.2.6 Access FAQ**

- As a user, I can view frequently asked questions (FAQ) from the settings page, so that I can quickly find answers and resolve common issues without contacting support.

### **5.2.3 Policy recommend**

 **5.2.3.1 View Personalized Policy Feed**

- As a user who wants to easily find suitable policies, I can view a personalized feed of recommended policies based on my entered profile information (e.g., age, occupation, income, residency), so that I can discover policies that are most relevant to my situation without complex searches.

 **5.2.3.2 Explore Category-Based Recommendations**

- As a user, I can browse policies organized into categories such as "Youth," "Small Business," or "Household Support," which are tailored according to my personal information, so that I can quickly explore specific types of policies that match my needs.

 **5.2.3.3 View Detailed Policy Information**

- As a user, I can tap a recommended policy card in the feed to open a detailed page with full information (e.g., eligibility, benefits, application steps, deadlines), so that I can clearly understand the policy and take action if it applies to me.

 **5.2.3.4 Exclude Specific Keywords**

- As a user who wants more relevant recommendations, I can exclude certain keywords from the recommendation algorithm, so that I do not see policies that are unrelated or irrelevant to my needs.

 **5.2.3.5 Bookmark Policies**

- As a user, I can add specific policies to my favorites (bookmark) list, so that I can easily return to them later and continuously track updates or application deadlines.

### **5.2.4 Policy Search**

 **5.2.4.1 Keyword Search for Policies**

- As a user looking for a specific type of policy, I can enter a keyword or phrase (e.g., “scholarship,” “small business support”) in the search bar, so that I can quickly find relevant policies without browsing the entire list.

 **5.2.4.2 View Search Results in List Format**

- As a user, after entering a keyword, I can view a list of matching policies displayed in a structured format (including title, brief description, and eligibility tag), so that I can easily compare policies and identify which ones are relevant to me.

 **5.2.4.3 Access Detailed Policy Information from Results**

- As a user, I can tap on any policy in the search results list to open its detail page, so that I can review eligibility, benefits, and application procedures in depth before deciding to apply.

### **5.2.5 Notification**

 **5.2.5.1 Receive Personalized Policy Notifications**

- As a user who doesn't want to miss important policies, I can receive notifications when new policies relevant to me are registered or when an application period is approaching, so that I can receive benefits in a timely manner without missing the deadline.

 **5.2.5.2 Receive App Policy Update Notifications**

- As a user, I can receive notifications when the app’s terms of service or operation policies are updated, so that I can stay informed about important changes that may affect my use of the service.

# 6. Non-functional Requirements
| Requirement | Details |
|-------------|------------|
|1.Information Reliability & Accuracy|The system must guarantee the accuracy and timeliness of all policy information. It will implement a regular, automated data verification and synchronization process with official government sources|
|2.Intuitive and User-Friendly Interface|The system's design will prioritize usability to cater to a wide demographic, including those less familiar with technology. The interface will emulate the intuitive design of popular social media apps like Instagram for the policy feed, and all complex government terminology will be automatically converted by the LLM into simple, easy-to-understand language to enhance readability and user comprehension.|
|3.Personalization|The core of the service is to provide a truly personalized feed. The system must go beyond simple keyword matching to deeply analyze the user's comprehensive profile, including their gender, age, occupation, and family relationships, to recommend policies that are perfectly suited for the user.|
|4.Security|As the service handles highly sensitive personal information, security is a critical requirement. All sensitive user data stored across servers will be protected with encryption, while JWT token-based access control will be enforced to safeguard all sensitive API endpoints|

# 7. User Interface Requirements
### ITDA overall interface
<img style="max-width: 100%; height: auto;" alt="image" src="https://github.com/user-attachments/assets/dcca88c8-d90f-4e0d-a332-bdd196423478" />

[proto link](
https://www.figma.com/proto/0VnjG6uwgqlo9pvtwLUAZw/%EC%9E%87%EB%8B%A4---SWPP-Team-08?node-id=68-2805&p=f&t=BSIXPTbvcN20Uthf-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1)