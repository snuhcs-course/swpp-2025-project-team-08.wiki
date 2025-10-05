# 1. Document Revision History
| Version |     Date    | Description |
|:-------:|:-----------:|:-----------:|
| 1.0.0   | 03 Oct 2025 | First Draft |
| 1.1.0   | 04 Oct 2025 | Fill the basic design documents  |
| 1.1.1   | 05 Oct 2025 | Add Pictures and details         |

# 2. System Design
## 2.1. System Architecture

<img width="100%" height="auto" alt="Screenshot 2025-10-05 at 3 15 47 PM" src="https://github.com/user-attachments/assets/5d647e47-dc72-4fd2-90f1-44fbbeb215c5" />

## 2.2. Class Diagrams and Data Models
### 2.2.1. Android Class Diagram

<img style="max-width: 100%; height: auto;" alt="UML class (1)" src="https://github.com/user-attachments/assets/1d7430a5-0620-4b33-ab3b-7d616b8a0871" />

The frontend class diagram consists of mainly three kind of classes.

- Activity: MainActivity is the main screen of the app. It is responsible for redirecting to login page or showing all pages.

- View Models: There are two view models in our app, which are MainViewModel and AuthViewModel. These view models handle all logic for every pages / auth logic for each.

- Composables: There are various composables rendering corresponding pages layouts. (diagram blocks with @Composable tag)

### 2.2.2. Backend Class Diagram
The core database architecture centers on two independent data resources: Users and Programs. The Users entity serves as the singular source for all eligibility data, encompassing demographic and economic factors like age, address, and household income. The Programs entity functions as the repository for all crawlable policy information, detailing the title, administering department, content, and applicable application dates. Crucially, these two main tables are currently unlinked. The system relies on an external matching service to correlate a User's attributes with the qualification criteria extracted from the Program's content to generate personalized recommendations.

<img style="max-width: 100%; height: auto;" alt="backend_class_diagram" src="https://github.com/user-attachments/assets/dfd03e94-aa70-4448-b118-4c3dfd0d579d" />

### 2.2.3. DB Model
**E-R Diagram**

<img style="max-width: 100%; height: auto;" alt="er_diagram" src="https://github.com/user-attachments/assets/e6d5739b-a02a-463d-9a7e-7aaef85df6bc" />


# 3. Testing Plan

### Unit Testing & Integration Testing

### Acceptance Testing