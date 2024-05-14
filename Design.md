Welcome to the career-cupid wiki!

High-level overview of the design diagram:

* **User** - This class represents a user in the system. It has attributes such as first name, last name, username, password, email, created at, updated at, disabled, and role. The role can be Admin, Job Seeker, or Recruiter.
* **Job Postin**g - This class represents a job posting in the system. It has attributes such as company, title, description, city, state, country, salary, industry, openings, remote, hybrid, full time, created at, updated at, applicants, skills, experience, recruiter ID, shortlisted applicants, and company logo.
* **Seeker** - This class represents a job seeker in the system. It inherits from the User class and may have additional attributes specific to job seekers, such as job titles, education, and resume.
* **Recruiter** - This class represents a recruiter in the system. It inherits from the User class and may have additional attributes specific to recruiters, such as company and website.

The following relationships are depicted between the classes:

* **User and Job Posting** - This is an association relationship. A user can apply for many job postings (modeled with a many-to-many relationship using an associative table).
* **Recruiter and Job Posting** - This is a composition relationship. A recruiter creates and owns job postings.
* **User and Seeker** - This is a specialization relationship. A user can be a seeker.
* **User and Recruiter** - This is a specialization relationship. A user can be a recruiter.

![image](https://github.com/shivani1805/career-cupid-be/assets/60648594/779cd635-8cad-4fc5-81bd-02949c32812f)