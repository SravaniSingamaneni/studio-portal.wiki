# **Overview**

The AaDvi Studio Portal implements a Continuous Integration and Continuous Delivery (CI/CD) process using Azure DevOps Pipelines and GitHub integration.

The CI/CD pipeline automates code validation, testing, quality checks, build generation, artifact publishing, and environment-based deployment promotions.

The primary objective of the pipeline is to ensure that code changes are validated and reviewed before being deployed to higher environments.

***

# **CI/CD Workflow**

### **Pipeline Flow Diagram**

      Developer        
         ↓
     GitHub Commit
         ↓
     Pull Request
         ↓
    Build Validation
         ↓
     Unit Testing
         ↓
   ESLint Validation
         ↓
    Angular Build
         ↓
    Docker Build
         ↓
   Artifact Publishing
         ↓
        DEV
         ↓
       QA/UAT
         ↓
     SIT/STAGING
         ↓
     PRODUCTION

***

# **Source Control Integration**

GitHub is integrated with Azure DevOps to trigger automated validation processes whenever code changes are submitted.

### **Automated Triggers**

* Commit Validation
* Pull Request Validation
* Merge Validation

### **Benefits**

* Early defect detection
* Automated validation
* Consistent deployment process
* Improved code quality

***

# **Continuous Integration**

The Continuous Integration process validates source code before deployment.

## **Dependency Installation**

The pipeline installs required application dependencies.

**Activity**

`ng install`

**Purpose**

Ensures all project dependencies are available before build execution.

***

## **Unit Testing**

The pipeline automatically executes Angular unit tests.

**Activity**

`ng test`

**Purpose**

Detect application issues before deployment.

***

## **ESLint Validation**

Static code analysis is executed as part of the build process.

**Activity**

`ng lint`

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/317a4bb5-6251-4af3-866c-55f56459eefb" />

**Purpose**

Enforce coding standards and detect quality issues.

***

## **Angular Build Validation**

Application source code is compiled and validated.

**Activity**

`ng build`

<img width="700" height="200" alt="image" src="https://github.com/user-attachments/assets/bff4eea1-2c50-4adb-8bdc-12e391d01f88" />

**Purpose**

Verify successful application compilation.

***

## **Docker Build Validation**

Application containerization is validated using Docker.

**Purpose**

Ensure container image creation succeeds before deployment promotion.

***

## **Artifact Publishing**

Build artifacts are generated and published for deployment.

**Purpose**

Allow deployment stages to use validated build outputs.

***

# **Continuous Delivery**

Following successful build validation, deployment stages are executed.

## **DEV Environment**

**Purpose**

Validate deployment process and basic application functionality.

**Activities**

* Deployment Verification
* Smoke Testing
* Initial Validation

***

## **QA Environment**

**Purpose**

Support functional testing and quality assurance activities.

**Activities**

* Functional Validation
* Integration Validation
* Defect Verification

***

## **STAGING Environment**

***

**Purpose**

Provide a production-like environment for final validation.

**Activities**

* Final Verification
* Release Readiness Validation
* Deployment Confirmation

***

## **Quality Gates**

The pipeline uses multiple validation checkpoints before code promotion.

### **Implemented Quality Gates**

* Pull Request Validation

* Unit Testing

* ESLint Validation

* Build Validation

* Docker Validation

* Environment Approval Validation

***

# **Challenges and Resolutions**

## **Pipeline Trigger Validation Issue**

**Problem**

Pipeline execution was being skipped during validation.

**Root Cause**

Pipeline trigger and environment configuration required review.

**Resolution**

Updated pipeline configuration and validated branch trigger behavior.

**Learning**

Always validate trigger configuration and environment dependencies during pipeline setup.

***

## **Environment Configuration Issue**

**Problem**

Deployment failed because the staging environment was unavailable.

**Root Cause**

Required environment was not configured in Azure DevOps.

**Resolution**

Created and configured the staging environment.

**Learning**

Environment names must be consistently maintained across Azure DevOps and pipeline configuration.

***

## **Unit Test Execution Failure**

**Problem**

Angular unit tests failed during build validation.

**Root Cause**

Component dependencies and test configuration required updates.

**Resolution**

Updated Angular test configurations and resolved component dependency issues.

**Learning**

Unit tests should be maintained together with application changes.

***

## **Chrome Headless Execution Issue**

**Problem**

Pipeline agent could not launch browser-based tests.

**Root Cause**

Build agent required headless browser execution.

**Resolution**

Configured Chrome Headless execution for pipeline-based testing.

**Learning**

CI environments differ from local environments and require dedicated test configurations.

***

## **ESLint Validation Failure**

**Problem**

The pipeline failed during lint validation.

**Root Cause**

TypeScript code contained explicit use of any.

**Resolution**

Implemented stronger typing and resolved validation violations.

**Learning**

Code quality validations improve maintainability and reduce technical debt.

***

# **Lessons Learned**

Implementation of the CI/CD pipeline provided valuable experience in:

* GitHub and Azure DevOps integration
* YAML pipeline development
* Environment management
* Automated testing
* Code quality enforcement
* Deployment automation
* Troubleshooting build failures
* Pull request validation workflows

The pipeline significantly improved deployment consistency, build reliability, and overall code quality.

***

