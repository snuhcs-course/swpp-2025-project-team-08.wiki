# 1. Document Revision History
~~

# 2. System Design
## 2.1. System Architecture

## 2.2. Class Diagrams and Data Models
### 2.2.1. Android Class Diagram


### 2.2.2. Backend Class Diagram
The core database architecture centers on two independent data resources: Users and Programs. The Users entity serves as the singular source for all eligibility data, encompassing demographic and economic factors like age, address, and household income. The Programs entity functions as the repository for all crawlable policy information, detailing the title, administering department, content, and applicable application dates. Crucially, these two main tables are currently unlinked. The system relies on an external matching service to correlate a User's attributes with the qualification criteria extracted from the Program's content to generate personalized recommendations.

<img width="914" height="411" alt="제목 없는 다이어그램 drawio" src="https://github.com/user-attachments/assets/dfd03e94-aa70-4448-b118-4c3dfd0d579d" />

### 2.2.3. DB Model
**E-R Diagram**

<img width="727" height="504" alt="ppsd" src="https://github.com/user-attachments/assets/e6d5739b-a02a-463d-9a7e-7aaef85df6bc" />


# 3. Testing Plan


~~