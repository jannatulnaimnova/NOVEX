# NOVEX

# Entity Relationship Diagram (ERD)



**Document Version:** 1.0  

**Project Name:** NOVEX  

**Database:** PostgreSQL  

**Backend:** Django REST Framework  

**Diagram Type:** Logical Entity Relationship Diagram  

**Document Status:** Initial Draft



---



## 1. Introduction



This document defines the initial Entity Relationship Diagram (ERD) for NOVEX, an All-in-One Global Student Ecosystem.



The diagram describes the major entities, their attributes, primary keys, foreign keys, and relationships.



The database design supports the 15 core NOVEX modules.



## 2. ERD Design Objectives



- Organize student and institutional information.

- Manage global universities and academic programs.

- Manage scholarships and research internships.

- Track applications and deadlines.

- Support learning and career development.

- Support community and mentorship features.

- Manage research resources and events.

- Maintain data verification and administrative records.



## 3. Entity Relationship Diagram



The following Mermaid ER diagram represents the initial logical database structure.



```mermaid

erDiagram



    USERS {

        bigint user_id PK

        string full_name

        string email UK

        string password_hash

        string role

        string account_status

        datetime created_at

        datetime updated_at

    }



    STUDENT_PROFILES {

        bigint profile_id PK

        bigint user_id FK

        bigint country_id FK

        string education_level

        string field_of_study

        decimal cgpa

        string preferred_degree

        datetime updated_at

    }



    COUNTRIES {

        bigint country_id PK

        string country_name

        string country_code UK

        string official_language

    }



    INSTITUTIONS {

        bigint institution_id PK

        bigint country_id FK

        string institution_name

        string institution_type

        string website_url

        string location

        string verification_status

    }



    DEGREE_PROGRAMS {

        bigint program_id PK

        bigint institution_id FK

        string program_name

        string degree_level

        string study_field

        decimal tuition_fee

        string currency

    }



    SCHOLARSHIPS {

        bigint scholarship_id PK

        bigint institution_id FK

        string scholarship_name

        string funding_type

        decimal funding_amount

        string currency

        date application_deadline

        string official_url

        string status

    }



    INTERNSHIPS {

        bigint internship_id PK

        bigint institution_id FK

        string internship_title

        string research_field

        int duration_months

        string funding_details

        date application_deadline

        string official_url

        string status

    }



    COURSES {

        bigint course_id PK

        bigint institution_id FK

        string course_name

        string provider

        string course_url

        string skill_level

    }



    LEARNING_RESOURCES {

        bigint resource_id PK

        bigint course_id FK

        string resource_title

        string resource_type

        string resource_url

    }



    APPLICATIONS {

        bigint application_id PK

        bigint user_id FK

        bigint scholarship_id FK

        bigint internship_id FK

        string application_status

        date submitted_date

        datetime created_at

    }



    APPLICATION_DOCUMENTS {

        bigint document_id PK

        bigint application_id FK

        string document_name

        string document_type

        string file_url

        datetime uploaded_at

    }



    SAVED_OPPORTUNITIES {

        bigint saved_id PK

        bigint user_id FK

        bigint scholarship_id FK

        bigint internship_id FK

        datetime saved_at

    }



    DEADLINE_REMINDERS {

        bigint reminder_id PK

        bigint user_id FK

        bigint application_id FK

        datetime reminder_datetime

        string reminder_status

    }



    NOTIFICATIONS {

        bigint notification_id PK

        bigint user_id FK

        string notification_type

        string title

        string message

        boolean is_read

        datetime created_at

    }



    RESUMES {

        bigint resume_id PK

        bigint user_id FK

        string resume_title

        string file_url

        datetime created_at

    }



    PORTFOLIO_PROJECTS {

        bigint project_id PK

        bigint user_id FK

        string project_title

        string description

        string project_url

        datetime created_at

    }



    EXAM_RESOURCES {

        bigint exam_resource_id PK

        string exam_name

        string resource_title

        string resource_url

        string resource_type

    }



    COMMUNITY_POSTS {

        bigint post_id PK

        bigint user_id FK

        string post_title

        text post_content

        datetime created_at

    }



    COMMENTS {

        bigint comment_id PK

        bigint post_id FK

        bigint user_id FK

        text comment_content

        datetime created_at

    }



    STUDY_GROUPS {

        bigint group_id PK

        bigint created_by FK

        string group_name

        string description

        datetime created_at

    }



    GROUP_MEMBERS {

        bigint membership_id PK

        bigint group_id FK

        bigint user_id FK

        datetime joined_at

    }



    MENTOR_PROFILES {

        bigint mentor_id PK

        bigint user_id FK

        string expertise

        string biography

        string availability

    }



    MENTORSHIP_SESSIONS {

        bigint session_id PK

        bigint mentor_id FK

        bigint student_user_id FK

        datetime session_datetime

        string session_status

    }



    RESEARCH_PAPERS {

        bigint paper_id PK

        bigint country_id FK

        string paper_title

        string authors

        string publication_url

        date publication_date

    }



    EVENTS {

        bigint event_id PK

        bigint institution_id FK

        string event_name

        string event_type

        datetime event_datetime

        string registration_url

    }



    EVENT_REGISTRATIONS {

        bigint registration_id PK

        bigint event_id FK

        bigint user_id FK

        datetime registered_at

        string registration_status

    }



    STUDY_PLANS {

        bigint plan_id PK

        bigint user_id FK

        string plan_title

        date start_date

        date end_date

    }



    TASKS {

        bigint task_id PK

        bigint plan_id FK

        bigint user_id FK

        string task_title

        date due_date

        string task_status

    }



    NOTES {

        bigint note_id PK

        bigint user_id FK

        string note_title

        text note_content

        datetime created_at

    }



    VERIFICATION_RECORDS {

        bigint verification_id PK

        bigint institution_id FK

        bigint admin_user_id FK

        string entity_type

        bigint entity_id

        string verification_status

        string source_url

        date verified_at

    }



    AUDIT_LOGS {

        bigint audit_id PK

        bigint admin_user_id FK

        string action

        string entity_type

        bigint entity_id

        datetime created_at

    }



    USERS ||--o| STUDENT_PROFILES : has

    COUNTRIES ||--o{ STUDENT_PROFILES : belongs_to

    COUNTRIES ||--o{ INSTITUTIONS : contains

    INSTITUTIONS ||--o{ DEGREE_PROGRAMS : offers

    INSTITUTIONS ||--o{ SCHOLARSHIPS : provides

    INSTITUTIONS ||--o{ INTERNSHIPS : provides

    INSTITUTIONS ||--o{ COURSES : offers

    COURSES ||--o{ LEARNING_RESOURCES : contains



    USERS ||--o{ APPLICATIONS : submits

    SCHOLARSHIPS o|--o{ APPLICATIONS : receives

    INTERNSHIPS o|--o{ APPLICATIONS : receives

    APPLICATIONS ||--o{ APPLICATION_DOCUMENTS : contains

    USERS ||--o{ SAVED_OPPORTUNITIES : saves

    SCHOLARSHIPS o|--o{ SAVED_OPPORTUNITIES : saved_as

    INTERNSHIPS o|--o{ SAVED_OPPORTUNITIES : saved_as

    USERS ||--o{ DEADLINE_REMINDERS : creates

    APPLICATIONS ||--o{ DEADLINE_REMINDERS : has

    USERS ||--o{ NOTIFICATIONS : receives



    USERS ||--o{ RESUMES : creates

    USERS ||--o{ PORTFOLIO_PROJECTS : builds



    USERS ||--o{ COMMUNITY_POSTS : publishes

    COMMUNITY_POSTS ||--o{ COMMENTS : contains

    USERS ||--o{ COMMENTS : writes



    USERS ||--o{ STUDY_GROUPS : creates

    STUDY_GROUPS ||--o{ GROUP_MEMBERS : includes

    USERS ||--o{ GROUP_MEMBERS : joins



    USERS ||--o| MENTOR_PROFILES : becomes

    MENTOR_PROFILES ||--o{ MENTORSHIP_SESSIONS : conducts

    USERS ||--o{ MENTORSHIP_SESSIONS : participates



    COUNTRIES ||--o{ RESEARCH_PAPERS : associated_with



    INSTITUTIONS ||--o{ EVENTS : organizes

    EVENTS ||--o{ EVENT_REGISTRATIONS : receives

    USERS ||--o{ EVENT_REGISTRATIONS : registers



    USERS ||--o{ STUDY_PLANS : creates

    STUDY_PLANS ||--o{ TASKS : contains

    USERS ||--o{ TASKS : manages

    USERS ||--o{ NOTES : writes



    INSTITUTIONS ||--o{ VERIFICATION_RECORDS : subject_of

    USERS ||--o{ VERIFICATION_RECORDS : administers

    USERS ||--o{ AUDIT_LOGS : performs

```



## 4. Relationship Summary



| Relationship | Type |

|---|---|

| Users - Student Profiles | One-to-One |

| Countries - Institutions | One-to-Many |

| Institutions - Degree Programs | One-to-Many |

| Institutions - Scholarships | One-to-Many |

| Institutions - Internships | One-to-Many |

| Users - Applications | One-to-Many |

| Applications - Documents | One-to-Many |

| Users - Notifications | One-to-Many |

| Users - Community Posts | One-to-Many |

| Community Posts - Comments | One-to-Many |

| Study Groups - Group Members | One-to-Many |

| Users - Study Plans | One-to-Many |

| Study Plans - Tasks | One-to-Many |

| Mentors - Mentorship Sessions | One-to-Many |



## 5. Database Integrity Rules



1. Every entity must have a primary key.

2. Foreign keys must reference valid records.

3. User email addresses must be unique.

4. Student profiles must reference valid users.

5. Application records must reference a valid user and one valid opportunity.

6. Application documents must belong to valid applications.

7. Group memberships must prevent duplicate membership.

8. Event registrations must prevent duplicate registration.

9. Important opportunity records must retain their official source URLs.

10. Database constraints must protect data consistency.



## 6. Important Implementation Notes



- The diagram represents the initial logical design, not the final production schema.

- Applications and Saved Opportunities use optional scholarship and internship references in this initial diagram. Database constraints must ensure exactly one opportunity type is selected.

- Verification Records use an entity type and entity ID pair. The application must validate the referenced record because a normal foreign key cannot enforce this polymorphic relationship.

- Foreign-key deletion behavior must be decided carefully. Historical applications, verification records, and audit logs should not be accidentally deleted.

- Funding amounts must use suitable decimal precision and currency codes.

- Dates and timestamps must use appropriate PostgreSQL date and timezone-aware timestamp types.

- Additional tables and relationships will be introduced during detailed module development.



## 7. Future Enhancements



- Advanced eligibility matching entities

- Multilingual content management

- Country-specific admission requirements

- Scholarship funding breakdown

- Application status history

- Notification preferences

- AI recommendation history

- Advanced analytics



## 8. Conclusion



This ERD provides the initial logical foundation for the NOVEX database.



It connects student accounts, global institutions, educational opportunities, applications, learning, career development, research, community, mentorship, events, productivity, and administration.



The next stage is to validate the entities and relationships before implementing the physical PostgreSQL schema.



---



**Document End**




