# **Solution Architecture**

## **Overview**

AaDvi Studio Portal is a customer-focused web application designed to simplify event planning, customized gifting, and customer engagement through a centralized digital platform.

The solution is built using a modern frontend architecture with automated CI/CD pipelines, source control management, quality validation processes, and cloud-based hosting.

The architecture is designed to support scalability, maintainability, and future enhancements such as customer authentication, order management, and backend API integration.

***

# **Current Architecture**

## **Architecture Diagram**

                    +------------------+
                    |     Customer     |
                    +------------------+
                             |
                             v
            +----------------------------------+
            |      AaDvi Studio Portal         |
            |        Angular Application       |
            +----------------------------------+
                             |
                             v
            +----------------------------------+
            |         GitHub Repository        |
            |                                  |
            |  Source Code                     |
            |  Feature Branches                |
            |  Pull Requests                   |
            +----------------------------------+
                             |
                             v
            +----------------------------------+
            |      Azure DevOps Pipeline       |
            +----------------------------------+
                             |
        +---------+----------+----------+---------+
        |         |          |          |         |
        v         v          v          v         v

 +------------+ +------------+ +-----------+ +-----------+
 | Build      | | Unit       | | ESLint    | | Docker    |
 | Validation | | Testing    | | Validation| | Build     |
 +------------+ +------------+ +-----------+ +-----------+
                             |
                             v
                 +----------------------+
                 | Artifact Publishing  |
                 +----------------------+
                             |
                             v
                     +--------------+
                     | DEV          |
                     +--------------+
                             |
                             v
                     +--------------+
                     | QA           |
                     +--------------+
                             |
                             v
                     +--------------+
                     | STAGING      |
                     +--------------+
                             |
                             v
                     +--------------+
                     | PROD         |
                     +--------------+
                             |
                             v
                  +--------------------+
                  | Vercel Hosting     |
                  +--------------------+