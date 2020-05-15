# Tables

In all tables, the id is the primary key unless stated otherwise, foreign keys are noted.

## Applications

*  **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table
*  **candidate_id** - integer, foreign key with the candidates table and used to associate a particular application to a candidate.
*  **job_listing_id** - integer, foreign key with the job_listings table and used to associate a particular job listing to an application.
* **status_id** - integer, foreign key with the application_status table and used to attribute a particular status to an application.
* **cv_path** - string, the path on disk to the cv that was uploaded by the candidate as part of their application.
* **cover_letter_path** - string, the path on disk to the cover letter that was uploaded by the candidate as part of their application, this can be null.
* **notes** - text, any recruiter notes about the application. These will not be seen by the applicant. This can be null.
* **timestamps** - updated and created time stamps when items are created and updated in the table.

## Application Status

*  **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
*  **status** - string, a text description of the application status

## Candidates

* **first_name** - string, contains the candidate's first name.
* **last_name** - string, contains the candidate's last name.
* **email** - string, contains the candidates email address.
* **cv_path** - string, contains the path on disk to the candidate's cv associated with their account (note that applications table may have different cv paths for the same candidate due to historic cvs)
* **cover_path** - string, contains the path on disk to the candiate's cover letter associated with their account (note that the applications table may have different cover paths for the same candidate due to historic cover letters), nullable.
* **recruiter_id** - integer, the foreign key to the recruiters table indicating who created this candidate. If the candidate is auto created when applying for a role then this column is filled with the recruiter_id of the job owner.
* **introductory_contact_complete** - boolean, confirms whether the candidate has been spoken to by a recruiter to introduce themselves/the company, either by email or by phone. This field defaults to false
* **current_salary** - string, the current salary that the candidate is earning, nullable.
* **desired_salary** - string, the salary that the candidate would like to be earning, nullable.
* **current_role** - string, the current role the candidate is employed as, nullable.
* **current_sector** - integer, foreign key to the job sectors table and shows the current sector that the candidate works in, nullable.
* **notes** - text, recruiter notes that the candidate cannot see, nullable.
* **deleted** - boolean, a field to allow for soft deletes of candidates.
* **timestamps** - created at and updated at for candidate records.

## Companies

This is a meta table required for the managing of different companies of recruiters that use clear ats.

 