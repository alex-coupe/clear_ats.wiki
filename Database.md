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

*  **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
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

*  **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
* **company_name** - string, the name of the company
* **location_id** - integer, foreign key to the location table to resolve the primary address of the company
* **telephone** - string, contact telephone address for the company
* **email** - string, contact email address for the company
* **website** - string, website for the company
* **timestamps** - created at and updated at for companies.

## Company Addresses

As with employers, companies may have more than 1 address and this table was designed to store that.

*  **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
*  **name** - string, a name to describe the address e.g. HQ
*  **address_one** - string, first line of address
*  **address_two** - string, second line of address, nullable
*  **address_three** - string, third line of address, nullable
*  **city** - string, city of the address
*  **state** - string, state of the address
*  **post_code** - string, postal code of the address
*  **timestamps** - created at and updated at for addresses


## Employers

An employer is an entity that a recruiter is acting on behalf of. It could be a separate company if for instance a recruitment agency is using clear, or it could be the same company as the recruiter if they are a hr team member using clear.

*  **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
* **name** - string, name of the employer
* **telephone** - string, contact telephone number for the employer
* **email** - string, contact email address for the company
* **website** - string, web address for the company
* **sector** - integer, foreign key to the job sectors table denoting the primary sector for the company
* **size** - string, denotes the size of the company. As its a string, format can vary i.e. 2-10 people vs large organisation
* **recruiter_id** - integer, foreign key to the recruiter table and denotes who created this employer
* **timestamps** - created at and updated at for employers

## Employer Addresses

An employer may have more than 1 site, they may wish to put up adverts at different sites. 

*  **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
*  **employer_id** - integer, foreign key into the employer table to link an employer to an address
*  **name** - string, a name to describe the address e.g. HQ
*  **address_one** - string, first line of address
*  **address_two** - string, second line of address, nullable
*  **address_three** - string, third line of address, nullable
*  **city** - string, city of the address
*  **state** - string, state of the address
*  **post_code** - string, postal code of the address
* **timestamps** - created at and updated at for employer addresses

## Employer Contacts

A table used for storing contacts within specific employers, for instance you could store members of the hr team for the company you regularly recruit for, in house recruitment teams will have less use for this table.

* **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
* **employer_id** - integer, foreign key into the employer table to link an employer to a contact.
* **name** - string, contact name.
* **telephone** - string, primary phone number for the contact.
* **mobile** - string, mobile number for the contact, nullable.
* **email** - string, email address for the contact, nullable.
* **job_title** - string, the title of the contact.
* **notes** - text, notes on the contact, only visible to the recruiter and nullable.
* **timestamps** - created at and updated at for employer contacts

## Job Listings

A table to store job adverts for roles.

* **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
* **employer_ref** - string, reference number for the job that the employer will have.
* **recruiter_ref** - string, recruiter reference if applicable, nullable
* **job_title** - string, the job title for the role being advertised.
* **remuneration** - string, the remuneration package for the job being advertised.
* **work_pattern** - string, the typical shifts or hours involved with the job.
* **holiday** - string, description of holiday entitlement.
* **key_tasks** - text, an overview of the key responsibilities and tasks that are involved in the job
* **require_qualifications** - text, qualifications required for the role, nullable
* **job_summary** - text, a brief summation of the job description
* **additional_requirements** - text, a place to list any additional requirements such as must be able to work weekends etc, nullable.
* **employer_location_id** - integer, foreign key to the employer location table and indicates where this job will be based.
* **expiry_date** - dateTime, when the job advert closes
* **live_date** - dateTime, if not going live at the point of creation then a date is added here, otherwise it will default to the current date.
* **job_description_url** - string, a location on disk to a document containing a full job description, nullable.
* **timestamps** - created at and updated at for job listings.

## Job Listing Recruiters

As more than one person may be responsible for the recruitment of a role, this table is designed to store that information.

* **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
* **job_listing_id** - integer, foreign key into the job listings table.
* **recruiter_id** - integer, foreign key into the recruiters table.
* **recruiter_relationship_id** - integer, foreign key into the recruiter relationships table and denotes the type of relationship between the recruiter and the job.

## Permissions 

A table that stores a list of user permissions available within clear.

*  **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
*  **description** - string, description of what the permission allows.

## Recruiters

Effectively the users table of the system.

*  **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
*  **first_name** - string, first name of the recruiter
*  **last_name** - string, last name of the recruiter
*  **email** - string, recruiter email address, acts as part of the login to the system and must be unique
*  **email_verified_at** - timestamp, denotes when the email address for the user has been verified, nullable.
*  **password** - string, stores a hash of the user's password.
*  **job_title** - string, the recruiter's job title
*  **telephone** - string, primary phone number
*  **mobile** - string, recruiter's mobile number, nullable.
*  **location_id** - integer, foreign key into the locations table to show where the recruiter works
*  **company_id** - integer, foreign key into the companies table to show who they work for.
*  **role_id** - integer, foreign key into the role table to show the current role of the user.
*  **timestamps** - created at and updated at for recruiters

## Recruiter Relationships

*  **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
*  **relationship** - string, a description of the relationship e.g. job owner

## Roles

*  **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
*  **role_name** - string, a name of a role e.g. admin, manager, recruiter etc
*  **company_id** - integer, foreign key into the company table so we know which company has which roles

## Role Permissions

As role and permissions is a many to many relationship, this table acts as a pivot.

*  **id** - auto incrementing integer starting at 0 and used to uniquely identify a record in the table.
*  **role_id** - integer, a foreign key into the role table.
*  **permission_id** - integer, a foreign key into the permission table
*  **active** - boolean, a flag to confirm whether the permission is active or not
 