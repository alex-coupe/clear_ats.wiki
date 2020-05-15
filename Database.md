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