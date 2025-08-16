# Product Requirements Document: Rapid Backend Development Framework

## 1. Introduction

This document outlines the requirements for a flexible, high-performance backend development framework designed to accelerate the creation of modern web applications. The framework will provide a solid foundation for building everything from simple content management systems (CMS) to complex applications with robust APIs and user management features.

The core philosophy of this product is to empower developers by automating repetitive tasks (like CRUD generation), providing a powerful and secure permission system out of the box, and offering a highly extensible architecture through a plugin system.

## 2. Target Audience

*   **Primary Audience**: Web developers (from junior to senior) who build and maintain the backend of web applications. They require a reliable, well-structured, and efficient tool to speed up their development workflow.
*   **Secondary Audience**: Small to medium-sized development teams and project managers who need a standardized, scalable foundation for their projects to ensure consistency and reduce development time.

## 3. System Architecture Overview

The system will be based on a logical, modular, three-tiered architecture to ensure a clean separation of concerns.

*   **Presentation Layer**: This is what the end-user interacts with.
    *   **Admin Panel**: A feature-rich, single-page application (SPA-like) interface for administrators. It should be customizable (e.g., skins/themes) and feature a dynamic, permission-based menu system, a multi-tab interface, and responsive design for different devices.
    *   **Frontend User Center**: A basic, clean interface for end-users to register, log in, manage their profiles, and view their data (e.g., scores, funds).

*   **Application Layer (Core Logic)**: This layer contains the main business logic and is organized into distinct modules.
    *   **Admin Module**: Contains all controllers and logic for backend management functions.
    *   **API Module**: Provides stateless, token-based RESTful APIs for programmatic access to the application's resources.
    *   **Frontend Module**: Handles the public-facing website and user center functionality.
    *   **Common Module**: A shared library containing core entities, business logic, services, and helper functions used by all other modules (e.g., User model, permission logic, file upload service).

*   **Data Persistence Layer**: This layer is responsible for data storage and retrieval.
    *   It will primarily use a relational database (e.g., MySQL, PostgreSQL).
    *   An Object-Relational Mapper (ORM) should be used for all database interactions to ensure code clarity and security.
    *   All core entities of the system will be represented as models.

## 4. Functional Requirements

### 4.1. User Management
| Feature ID | Feature Name | Description |
|---|---|---|
| FUN-USR-01 | User Registration | Users can register with a username/password, email, or mobile number. Registration CAPTCHA should be supported and configurable. |
| FUN-USR-02 | User Login | Users can log in using their credentials. Login CAPTCHA and brute-force protection (e.g., temporary lockout after failed attempts) must be implemented. |
| FUN-USR-03 | User Profile | Registered users have a profile with basic information (nickname, avatar, etc.) and a unique profile URL. |
| FUN-USR-04 | Avatar Handling | Users can upload a custom avatar. If no avatar is provided, a default one should be generated based on the user's nickname/initials. |
| FUN-USR-05 | Account Verification | The system must track the verification status of a user's email and mobile number. |
| FUN-USR-06 | User Groups / Roles | Every user belongs to a user group, which defines their permissions on the frontend. |

### 4.2. Permissions & Access Control (RBAC)
| Feature ID | Feature Name | Description |
|---|---|---|
| FUN-ACL-01 | Backend Admin Management | A super admin can create, view, edit, and delete other admin accounts. |
| FUN-ACL-02 | Backend Role Management | Admins can create and manage roles (groups), assigning a specific set of permissions to each role. |
| FUN-ACL-03 | Backend Permission Rules | Permissions (rules) are the fundamental unit of access control. A rule corresponds to a specific action or resource (e.g., a menu item, a controller method, an API endpoint). |
| FUN-ACL-04 | Hierarchical Permissions | The permission system should be hierarchical. An admin can only manage admins and roles that are their subordinates. |
| FUN-ACL-05 | Conditional Permissions | Rules can have conditions attached (e.g., an editor can only modify their own articles). |
| FUN-ACL-06 | Dynamic Menu Generation | The admin panel's navigation menu must be generated dynamically based on the logged-in admin's permissions. |

### 4.3. Economic & Gamification System
| Feature ID | Feature Name | Description |
|---|---|---|
| FUN-EGM-01 | User Money/Balance | The system must support a virtual currency/balance for each user. |
| FUN-EGM-02 | User Score/Points | The system must support a points system for each user. |
| FUN-EGM-03 | Transactional Integrity | All changes to money and score must be transactional to prevent data corruption. |
| FUN-EGM-04 | Transaction Logging | Every change in a user's money or score must be logged with details (before/after balance, amount, memo). |
| FUN-EGM-05 | Leveling System | Users can gain levels based on their accumulated score, according to a configurable level-up threshold. |

### 4.4. Content & Data Management
| Feature ID | Feature Name | Description |
|---|---|---|
| FUN-CDM-01 | CRUD Scaffolding | Provide a command-line tool to automatically generate the Controller, Model, Views, and JS files for a given database table. |
| FUN-CDM-02 | Generic Category System | A flexible category system that can be used to classify any type of content (e.g., articles, products). |
| FUN-CDM-03 | Database-driven Configuration | Allow administrators to manage site-wide settings and configurations directly from the admin panel. |
| FUN-CDM-04 | File Upload & Management | A robust file upload system that supports large file chunking, drag-and-drop uploads, and integration with cloud storage providers (e.g., S3, OSS). |

### 4.5. Plugin & Extension System
| Feature ID | Feature Name | Description |
|---|---|---|
| FUN-PEX-01 | Plugin Lifecycle | Admins can install, uninstall, enable, and disable plugins from the admin panel. |
| FUN-PEX-02 | Plugin Isolation | Plugins should be self-contained modules. Enabling/disabling a plugin should not break the core system. |
| FUN-PEX-03 | Plugin Marketplace | The framework should be able to connect to a remote marketplace to fetch and install new plugins. |

### 4.6. API Module
| Feature ID | Feature Name | Description |
|---|---|---|
| FUN-API-01 | Token-based Authentication | The API must use a secure, token-based authentication mechanism (e.g., JWT) for stateless requests. |
| FUN-API-02 | API Documentation | Provide a tool to automatically generate API documentation from the code (e.g., from annotations). |
| FUN-API-03 | Shared Permissions | The API should respect the same user permission system as the frontend (i.e., a user's access to resources is consistent across platforms). |

## 5. Non-Functional Requirements

| Requirement ID | Category | Description |
|---|---|---|
| NFR-SEC-01 | Security | Must include protection against common vulnerabilities like CSRF, XSS, and SQL Injection. Implements secure password hashing and brute-force login protection. |
| NFR-SEC-02 | Secure Access | Admin panel and other sensitive areas should only be accessible over HTTPS in a production environment. |
| NFR-PRF-01 | Performance | The framework should be optimized for speed. This includes caching for database queries, configurations, and menus. Frontend assets (JS/CSS) should be minified and bundled. |
| NFR-USA-01 | Usability | The admin panel should be intuitive and easy to use. The UI should be clean, responsive, and provide feedback for user actions. |
| NFR-USA-02 | Internationalization (i18n) | All text in the user interface (both backend and frontend) must be translatable into multiple languages. |
| NFR-EXT-01 | Extensibility | The architecture must be modular and based on plugins to allow developers to easily add new functionality without modifying the core code. |
| NFR-CMP-01 | Compatibility | The frontend should be compatible with all modern web browsers (Chrome, Firefox, Safari, Edge). |
