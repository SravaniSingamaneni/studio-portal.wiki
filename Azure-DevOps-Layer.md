# **DevOps**

Azure DevOps is used to manage project planning and deployment automation.

## **Core Services**

### **Azure Boards**

Used for:

* Epic Management
* Feature Tracking
* User Stories
* Task Management
* Sprint Planning

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/9aa27b46-b0b9-45a2-80a8-f1b642fc49b5" />

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/aa16504e-b792-44c2-aec0-bb8c5d6faa0c" />

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/ec169f72-d647-4817-99ab-fb351c0dd94c" />

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/9a95f9ed-ddf9-44fb-8a56-beabbed5a17e" />

### **Azure Pipelines**

Used for:

* Build Validation
* Automated Testing
* Code Quality Checks
* Deployment Automation

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/4e632063-5c84-474e-8828-1d2966b09ecb" />

***

# **Continuous Integration (CI) Layer**

The CI process automatically validates application changes.

### **Validation Activities**

* Dependency Installation
* Unit Testing
* ESLint Validation
* Angular Build Validation
* Docker Build Validation
* Artifact Publishing

This ensures code quality before deployment.

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/bc0d6660-88a2-41b4-aaf9-b5a108b990f8" />

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/137316d0-266b-4d74-8498-e35738c57ef3" />

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/a2ca268b-ec2e-4370-803d-46bd605b11bd" />

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/2e1b6601-1a88-45a2-81ea-51809e4628d0" />

***

# **Continuous Deployment / Continuous Delivery (CD) Environments**

The deployment process promotes validated artifacts through multiple environments.

## **Environment Flow**

      Development

          |
       
        QA/UAT

          |

      SIT/Staging
         
          |

      Production

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/0edccdf7-30bb-4fed-ad91-22b75c5067b8" />

***

### **Purpose**

**Development**

Used for initial deployment verification.

**QA (Quality Assurance) /UAT**

Used for functional validation and testing.

**SIT/Staging**

Used for final validation before production release.

**Production**

Used for live customer access.

***

# **Hosting Layer**

The current version of the AaDvi Studio Portal is hosted using Vercel.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/41a28ba5-25f8-4b0d-91cf-1ac26c5f8407" />

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/2ad74e9c-bc6a-4e3a-909b-79fa1a0c64cc" />

### **Hosting Responsibilities**

* Application Hosting
* Static Content Delivery
* HTTPS Support
* Deployment Distribution

***

# **Design Principles**

The solution architecture is designed following the principles below:

* Modular Architecture
* Reusable Components
* Separation of Concerns
* Automated Validation
* Continuous Integration & Delivery
* Scalability for Future Enhancements

***
