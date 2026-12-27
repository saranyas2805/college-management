# CampusFlow — College Task & Assignment Portal

A Java 21 + Spring Boot foundation for a focused college task and assignment system.

## Product scope
- Separate Student, Staff, Mentor and College Management sign-in experiences.
- Student identity: roll number + registered phone verification (production should use OTP; never treat a phone number alone as a password).
- Staff identity: staff ID + password.
- Mentor identity: mentor ID + password; strict mentor-to-mentee mapping so each mentor sees only assigned students.
- College Management: separate college-wide work area and oversight.
- Academic grouping: department → year → section → student.
- Staff-created department assignments and tasks; student submissions and status updates.
- Mentor-created tasks and assignments scoped to mapped mentees.
- Separate management-only college work.
- Text responses and file attachments (images, PDF, DOC/DOCX and other allow-listed formats).
- Dark/light appearance setting.

## Technology
- Java 21, Spring Boot 3.4, Spring Security, Spring Data JPA.
- H2 for local development; PostgreSQL via environment variables for deployment.
- BCrypt password hashing; role-based endpoint authorization.
- Upload limit currently configured to 15 MB. Production file storage must use private object storage, randomized object keys, MIME/signature validation, malware scanning, and per-role download authorization.

## Run locally
```bash
mvn spring-boot:run
```
Open http://localhost:8080.

## Important status
The first commit establishes the Java application, security configuration, storage/database configuration, and a responsive UI preview. The current sign-in modal and task cards are **not yet connected to real authentication or persistent task data**. Do not use this preview with real student information. Next implementation work is the database model, OTP/password authentication, role-scoped task APIs, mentor mapping, submission/file endpoints, and automated authorization tests.

## Production security checklist
- Use HTTPS and secure, HttpOnly, SameSite session cookies.
- Implement OTP verification with rate limits for student phone sign-in; use passwords + MFA for staff, mentors and management.
- Enforce department/year/section and mentor ownership on the server for every read/write.
- Store uploads outside the web root and serve only after authorization checks.
- Add audit logs for management actions and submission changes.
- Use PostgreSQL and private object storage; configure secrets as deployment environment variables.
