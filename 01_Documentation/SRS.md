# NOVEX

# Software Requirements Specification (SRS)



**Document Version:** 1.0  

**Project Name:** NOVEX  

**Product Type:** Global Education Opportunity Intelligence Platform  

**Document Status:** Initial Draft  

**Target Audience:** Worldwide Students  

**Development Approach:** Agile  

**Planned MVP Timeline:** 60 Days



---



## Document Purpose



This Software Requirements Specification (SRS) defines the functional and non-functional requirements, system behavior, user interactions, technical constraints, and operational expectations of the NOVEX platform.



This document will serve as a technical reference for developers, designers, testers, project administrators, and other stakeholders throughout the software development lifecycle.



## 1. Introduction



### 1.1 Purpose



NOVEX aims to provide a centralized global student ecosystem where students can discover educational opportunities, manage applications, access learning resources, develop careers, and receive personalized academic guidance.



This SRS describes how the system should operate and what requirements must be satisfied during development.



### 1.2 Scope



NOVEX will be developed as a responsive web-based platform with the possibility of future mobile application support.



The platform will initially focus on:



- Global university and college discovery.

- Scholarship and financial aid information.

- Internship and research opportunities.

- Learning resources and online courses.

- AI-assisted student guidance.

- Application and deadline management.

- Career development resources.

- Verified educational information.



The long-term platform vision includes all 15 modules defined in the NOVEX PRD.



### 1.3 Intended Audience



This document is intended for:



1. Software Developers

2. UI/UX Designers

3. Database Engineers

4. Software Testers

5. System Administrators

6. Project Stakeholders

7. Educational Institution Partners



### 1.4 Definitions and Abbreviations



| Term | Definition |

|---|---|

| SRS | Software Requirements Specification |

| PRD | Product Requirements Document |

| MVP | Minimum Viable Product |

| UI | User Interface |

| UX | User Experience |

| API | Application Programming Interface |

| AI | Artificial Intelligence |

| DBMS | Database Management System |

| RBAC | Role-Based Access Control |

| HTTPS | Hypertext Transfer Protocol Secure |

| OER | Open Educational Resources |



---



## 2. Overall System Description



### 2.1 Product Perspective



NOVEX will operate as a centralized platform connecting students with educational institutions, scholarship providers, research organizations, learning resources, and career opportunities.



The system will use a modular architecture to support independent development and future expansion of its major features.



### 2.2 Product Objectives



The primary objectives are:



- Reduce the difficulty of finding global education opportunities.

- Provide reliable and verified information.

- Make educational costs more transparent.

- Help students identify relevant scholarships and internships.

- Simplify application and deadline management.

- Support academic and professional development.

- Provide accessible educational resources worldwide.



### 2.3 Operating Environment



The platform should support:



- Modern desktop web browsers.

- Mobile web browsers.

- Windows, macOS, Linux, Android, and iOS browser environments.

- Secure internet communication.

- Cloud-based application hosting.



### 2.4 User Classes



The system will support the following user categories:



**Student:** Searches opportunities, manages profiles, saves opportunities, and tracks applications.



**Administrator:** Manages platform information, verifies opportunities, and supervises system content.



**Institution Representative:** May manage approved institutional profiles and publish authorized opportunities in future releases.



**Guest Visitor:** Can access publicly available platform information without registering, subject to platform access policies.



---



## 3. Functional Requirements



Functional requirements describe the specific operations and services that the NOVEX system must provide.



### 3.1 User Registration and Authentication



**FR-001:** The system shall allow new users to create an account using their full name, email address, and password.



**FR-002:** The system shall validate email addresses and prevent duplicate account registration.



**FR-003:** The system shall securely store passwords using an industry-standard password hashing algorithm.



**FR-004:** The system shall allow registered users to log in and log out.



**FR-005:** The system shall provide password reset functionality through a verified email address.



**FR-006:** The system shall support role-based access control for students and administrators.



### 3.2 Student Profile Management



**FR-007:** The system shall allow students to create and update their profiles.



**FR-008:** Student profiles shall include academic background, current education level, field of study, academic interests, and preferred study destinations.



**FR-009:** The system shall allow students to specify language proficiency and relevant academic qualifications.



**FR-010:** The system shall allow students to manage their profile information and privacy settings.



### 3.3 University and College Hub



**FR-011:** The system shall allow users to search for universities and colleges worldwide.



**FR-012:** Users shall be able to filter institutions by country, degree level, subject, and other available criteria.



**FR-013:** The system shall display university profiles, programmes, admission requirements, and official website links.



**FR-014:** The system shall display tuition fees, application fees, and estimated living costs where verified information is available.



**FR-015:** The system shall provide official application portal links whenever available.



### 3.4 Scholarship and Financial Aid Hub



**FR-016:** The system shall allow users to search for scholarships and financial aid opportunities.



**FR-017:** Users shall be able to filter scholarships by country, degree level, funding type, and eligibility criteria.



**FR-018:** The system shall display scholarship coverage, eligibility requirements, deadlines, and official source links.



**FR-019:** The system shall distinguish fully funded, partially funded, and other funding opportunities.



**FR-020:** The system shall display the last verification date and verification status of scholarship information.



### 3.5 Internship and Research Hub



**FR-021:** The system shall allow students to discover international internships and research opportunities.



**FR-022:** Users shall be able to filter opportunities by research field, location, duration, and funding availability.



**FR-023:** The system shall display eligibility criteria, programme duration, application deadlines, and official application links.



**FR-024:** The system shall provide access to relevant research programme and institutional information.



### 3.6 Learning and Online Courses Hub



**FR-025:** The system shall provide access to online courses and educational resources.



**FR-026:** Users shall be able to search learning resources by subject, skill, and difficulty level.



**FR-027:** The system shall identify free and paid learning resources where pricing information is available.



**FR-028:** The system shall provide links to the original course providers.



### 3.7 AI Student Assistant



**FR-029:** The system shall provide AI-assisted educational guidance based on available student profile information.



**FR-030:** The system shall recommend potentially relevant universities, scholarships, and internships.



**FR-031:** The system shall explain the reasons behind eligibility recommendations.



**FR-032:** The system shall identify missing requirements when sufficient opportunity criteria are available.



**FR-033:** AI-generated recommendations shall be presented as guidance rather than guaranteed admission or funding decisions.



### 3.8 Career and Portfolio Hub



**FR-034:** The system shall provide resources for CV and portfolio development.



**FR-035:** Users shall be able to organize academic projects, skills, and achievements.



**FR-036:** The system shall provide career development and interview preparation resources.



### 3.9 Exam Preparation Hub



**FR-037:** The system shall provide access to IELTS, TOEFL, GRE, and other relevant exam preparation resources.



**FR-038:** Users shall be able to discover practice materials and learning resources by examination type.



### 3.10 Application Management Hub



**FR-039:** The system shall allow students to save educational opportunities.



**FR-040:** The system shall allow students to track application progress.



**FR-041:** The system shall provide a deadline calendar for saved opportunities.



**FR-042:** The system shall allow users to manage application checklists and relevant document preparation tasks.



**FR-043:** The system shall notify users about upcoming deadlines and relevant opportunity updates.



### 3.11 Global Student Community



**FR-044:** The system shall provide discussion and knowledge-sharing features.



**FR-045:** Users shall be able to participate in discussions according to community guidelines and moderation policies.



### 3.12 Mentorship Hub



**FR-046:** The system shall support discovery of academic, research, and career mentorship resources.



**FR-047:** Future releases may support mentor profiles and mentorship requests.



### 3.13 Research and Digital Library



**FR-048:** The system shall provide access to research resources and open educational materials.



**FR-049:** Users shall be able to discover research materials by topic and subject.



### 3.14 Study Abroad Guide



**FR-050:** The system shall provide country-specific study information.



**FR-051:** The system shall display relevant information about estimated living costs, accommodation, and visa guidance with official source references where available.



### 3.15 Competitions and Events



**FR-052:** The system shall allow users to discover competitions, hackathons, workshops, webinars, and academic events.



**FR-053:** The system shall display event details, eligibility requirements, and registration links.



### 3.16 Student Productivity Hub



**FR-054:** The system shall allow students to manage study tasks, goals, and schedules.



**FR-055:** The system shall provide tools for organizing academic activities.



### 3.17 Institution and Admin Hub



**FR-056:** The system shall allow authorized administrators to manage university and opportunity information.



**FR-057:** The system shall allow administrators to verify and update educational opportunity records.



**FR-058:** The system shall maintain verification status and source information for relevant records.



**FR-059:** The system shall support content moderation and administrative reporting.



---



## 4. Non-Functional Requirements



Non-functional requirements define the quality attributes, operational standards, and performance expectations of the NOVEX platform.



### 4.1 Performance



**NFR-001:** The platform should aim to load standard pages within 3 seconds under normal network and server conditions.



**NFR-002:** Search operations should return results within 3 seconds under normal operating conditions.



**NFR-003:** The system shall optimize database queries and API responses to support efficient data retrieval.



### 4.2 Security



**NFR-004:** All communication between clients and servers shall use HTTPS.



**NFR-005:** User passwords shall be stored using secure password hashing.



**NFR-006:** The system shall implement role-based access control.



**NFR-007:** The system shall validate and sanitize user inputs to reduce common security risks.



**NFR-008:** Authentication and authorization mechanisms shall protect restricted resources.



**NFR-009:** Sensitive configuration values and API credentials shall not be exposed in public source code.



### 4.3 Privacy



**NFR-010:** The platform shall collect only the personal information necessary to provide its services.



**NFR-011:** Users shall be informed about how their information is collected and used.



**NFR-012:** Access to personal student information shall be restricted to authorized operations.



**NFR-013:** The platform shall provide appropriate account and data management controls.



### 4.4 Reliability and Availability



**NFR-014:** The system should handle unexpected application errors gracefully.



**NFR-015:** The system shall maintain appropriate database backup and recovery procedures.



**NFR-016:** The system should provide clear error messages without exposing sensitive technical information.



### 4.5 Scalability



**NFR-017:** The application architecture shall support future increases in users, opportunities, and institutional records.



**NFR-018:** The database design shall support expansion to additional countries, institutions, and opportunity categories.



**NFR-019:** The modular architecture shall allow new features to be introduced without requiring a complete system redesign.



### 4.6 Usability and Accessibility



**NFR-020:** The platform shall provide a consistent and understandable user interface.



**NFR-021:** The interface shall support desktop, tablet, and mobile screen sizes.



**NFR-022:** The platform should follow WCAG 2.2 accessibility guidelines where applicable.



**NFR-023:** Navigation, forms, and search features shall be designed for ease of use.



### 4.7 Compatibility



**NFR-024:** The platform shall support modern versions of major web browsers.



**NFR-025:** The interface shall remain usable across supported operating systems and devices.



### 4.8 Maintainability



**NFR-026:** The source code shall follow consistent naming and documentation practices.



**NFR-027:** The system shall use modular components and clearly defined API interfaces.



**NFR-028:** Automated testing should be used to verify important application functionality.



### 4.9 Data Quality and Verification



**NFR-029:** Educational opportunity records should include their official source URLs whenever available.



**NFR-030:** Verified records shall include verification status and last verified date.



**NFR-031:** Estimated costs shall be clearly distinguished from officially published fees.



**NFR-032:** Expired or outdated opportunities shall be identified and handled appropriately.



### 4.10 Internationalization



**NFR-033:** The platform architecture should support multiple languages.



**NFR-034:** The system shall support international date, time, and currency presentation.



**NFR-035:** Opportunity deadlines shall identify the relevant timezone whenever available.



---



## 5. External Interface Requirements



### 5.1 User Interface



The platform shall provide:



- Responsive homepage.

- Registration and login screens.

- Student dashboard.

- University and scholarship search pages.

- Internship and research opportunity pages.

- Opportunity details pages.

- Application tracking dashboard.

- Administrative dashboard.



### 5.2 Software Interfaces



The platform is expected to integrate with:



- Frontend: React with TypeScript.

- Backend: Python with Django REST Framework.

- Database: PostgreSQL.

- AI services: Approved AI model APIs or internally developed matching logic.

- Email services: An email delivery provider.

- External information sources: Official university and scholarship websites.



### 5.3 Communication Interfaces



- Client-server communication shall use HTTPS.

- Frontend and backend communication shall use REST APIs.

- Data exchange shall primarily use JSON.

- Authentication tokens or secure sessions shall protect authenticated requests.



---



## 6. System Constraints



1. The initial release shall prioritize core MVP functionality.

2. Educational information accuracy depends on available official sources and verification processes.

3. Third-party API availability may affect integrated services.

4. AI recommendations shall not replace official institutional admission decisions.

5. The platform shall not claim guaranteed admission, scholarships, or employment.

6. Initial application processes shall direct users to official application portals rather than collecting university application fees.



---



## 7. Database and Data Requirements



### 7.1 Database Management System



**DBR-001:** The platform shall use PostgreSQL as its primary relational database management system.



**DBR-002:** The database shall support structured storage of user accounts, student profiles, institutions, opportunities, applications, and notifications.



**DBR-003:** The database schema shall use primary keys and foreign keys to maintain entity relationships.



### 7.2 Core Data Entities



The database is expected to manage the following entities:



| Entity | Purpose |

|---|---|

| Users | Stores account and authentication-related information |

| Student Profiles | Stores academic and preference information |

| Countries | Stores country information |

| Universities | Stores institutional information |

| Programmes | Stores academic programme details |

| Scholarships | Stores scholarship opportunities |

| Internships | Stores internship and research opportunities |

| Applications | Tracks student application progress |

| Notifications | Stores user notification records |

| Verification Records | Maintains information verification history |

| Saved Opportunities | Stores student-saved opportunities |

| Deadline Reminders | Stores application deadline reminders |



### 7.3 Data Integrity



**DBR-004:** Each database entity shall have a unique identifier.



**DBR-005:** The system shall enforce appropriate relational constraints.



**DBR-006:** Duplicate records shall be identified and handled through validation procedures.



**DBR-007:** Required fields shall not accept invalid or incomplete data.



### 7.4 Opportunity Data Requirements



Each educational opportunity should support the following information where applicable:



- Opportunity title.

- Opportunity category.

- Country and institution.

- Degree or programme level.

- Subject or research field.

- Eligibility requirements.

- Application opening date.

- Application closing date.

- Funding information.

- Application fee.

- Tuition fee where applicable.

- Official source URL.

- Official application URL.

- Verification status.

- Last verified date.

- Academic year or applicable period.



### 7.5 Cost Transparency Requirements



**DBR-008:** Officially published application and tuition fees shall be stored with their currency and applicable academic period.



**DBR-009:** Estimated living and accommodation costs shall be identified as estimates.



**DBR-010:** The system shall preserve source information for displayed financial data.



**DBR-011:** The application route shall identify whether direct application is available or an authorized representative is required, when that information is officially documented.



### 7.6 Data Backup and Recovery



**DBR-012:** The database shall have a documented backup strategy.



**DBR-013:** Recovery procedures shall be tested before production deployment.



**DBR-014:** Access to database backups shall be restricted to authorized personnel.



---



## 8. System Architecture Requirements



### 8.1 Architecture Style



NOVEX shall initially follow a modular monolithic architecture.



This approach will allow the development team to maintain a single deployable backend while separating major business functions into logical modules.



### 8.2 Architecture Components



The platform shall contain the following logical components:



1. Frontend Presentation Layer.

2. Backend API Layer.

3. Authentication and Authorization Layer.

4. Business Logic Layer.

5. AI and Matching Layer.

6. Data Access Layer.

7. PostgreSQL Database Layer.

8. External Integration Layer.



### 8.3 Technology Requirements



| Layer | Technology |

|---|---|

| Frontend | React |

| Programming Language | TypeScript |

| UI Styling | Tailwind CSS |

| Backend | Python |

| Backend Framework | Django REST Framework |

| Database | PostgreSQL |

| API Architecture | REST API |

| Version Control | Git and GitHub |

| UI/UX Design | Figma |

| Deployment | Cloud Hosting |



### 8.4 API Requirements



**SAR-001:** The backend shall expose RESTful API endpoints for supported platform operations.



**SAR-002:** API responses shall use a consistent JSON structure.



**SAR-003:** Restricted API endpoints shall require appropriate authentication and authorization.



**SAR-004:** API input validation shall be implemented on the server side.



**SAR-005:** API errors shall return appropriate HTTP status codes and understandable error messages.



### 8.5 Modularity



**SAR-006:** Authentication, university discovery, scholarship discovery, internship discovery, and application management shall be maintained as logically separate modules.



**SAR-007:** Future modules shall be integrated without unnecessary changes to existing core functionality.



### 8.6 AI Integration



**SAR-008:** AI-assisted recommendations shall use available student profile information and opportunity requirements.



**SAR-009:** The matching process should provide understandable reasons for its recommendations.



**SAR-010:** AI responses shall be distinguished from verified official information.



---



## 9. Testing Requirements



### 9.1 Testing Objectives



Testing shall verify that NOVEX meets its functional, security, performance, and usability requirements.



### 9.2 Unit Testing



**TR-001:** Individual functions and backend components shall be tested independently.



**TR-002:** Critical business logic, including eligibility matching and deadline calculations, shall have automated tests.



### 9.3 Integration Testing



**TR-003:** Frontend and backend API integration shall be tested.



**TR-004:** Database operations and relationships shall be tested.



**TR-005:** Authentication and authorization integration shall be tested.



### 9.4 Functional Testing



**TR-006:** Registration, login, and password reset workflows shall be tested.



**TR-007:** University, scholarship, and internship search functions shall be tested.



**TR-008:** Saving opportunities and tracking applications shall be tested.



**TR-009:** Notification and deadline reminder functions shall be tested.



### 9.5 Security Testing



**TR-010:** Authentication and access-control mechanisms shall be tested.



**TR-011:** Input validation and common web application security risks shall be assessed.



**TR-012:** Sensitive information exposure shall be checked.



### 9.6 Performance Testing



**TR-013:** Search response times shall be measured under representative workloads.



**TR-014:** Application behavior under increased concurrent usage shall be evaluated.



### 9.7 Usability and Accessibility Testing



**TR-015:** Core workflows shall be tested on desktop and mobile screen sizes.



**TR-016:** Keyboard navigation and accessibility behavior shall be evaluated.



### 9.8 User Acceptance Testing



**TR-017:** Representative users shall evaluate the main student workflows before MVP release.



**TR-018:** Identified critical defects shall be resolved before production deployment.



---



## 10. Acceptance Criteria



The NOVEX MVP shall be considered ready for release when the following conditions are satisfied:



1. Users can register, log in, and securely manage their accounts.

2. Students can create and update their profiles.

3. Users can search available university records.

4. Users can search available scholarship records.

5. Users can search available internship and research records.

6. Opportunity details display available eligibility and deadline information.

7. Official source and application links are provided where available.

8. Students can save opportunities and track application progress.

9. Administrators can manage and verify opportunity information.

10. Core workflows pass their required functional tests.

11. No unresolved critical security defects remain.

12. The application is deployed and accessible in the supported environment.



---



## 11. Deployment Requirements



### 11.1 Deployment Environment



The production environment shall provide:



- A supported application hosting environment.

- A managed or securely hosted PostgreSQL database.

- HTTPS-enabled domain access.

- Environment-based configuration.

- Application and error logging.

- Database backup facilities.



### 11.2 Deployment Process



**DR-001:** Source code shall be maintained in a version-controlled Git repository.



**DR-002:** Production configuration and secrets shall be stored securely outside public source code.



**DR-003:** Database migrations shall be applied through a controlled deployment process.



**DR-004:** The deployed application shall be tested before public release.



**DR-005:** Backup and recovery procedures shall be documented.



### 11.3 Maintenance



The system shall support:



- Bug fixes and security updates.

- Database maintenance.

- Opportunity information updates.

- Performance monitoring.

- Regular dependency updates.



---



## 12. Future Enhancements



The following capabilities may be introduced in later releases:



1. Dedicated Android and iOS applications.

2. Advanced AI-based opportunity matching.

3. Multilingual user interfaces.

4. University and institutional partnerships.

5. Direct institutional application integrations where officially supported.

6. Advanced analytics and personalized dashboards.

7. Expanded mentorship and student community services.

8. Advanced research discovery tools.

9. Additional notification channels.

10. Expanded global educational data coverage.



---



## 13. Assumptions and Dependencies



1. Students will have access to an internet-connected device.

2. Official educational information will be collected from accessible and permitted sources.

3. External service integrations may require third-party accounts or APIs.

4. AI functionality may depend on external model providers or available computing resources.

5. Institutional information may change and will require periodic verification.

6. Actual feature availability will depend on the selected MVP scope and development resources.



---



## 14. Document Approval



| Role | Responsibility | Status |

|---|---|---|

| Project Owner | Review and approve requirements | Pending |

| Development Team | Technical review | Pending |

| Testing Team | Testability review | Pending |



**Document Version:** 1.0  

**Document Status:** Initial Draft






