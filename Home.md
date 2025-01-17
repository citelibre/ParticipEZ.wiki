![CiteLibre logo](https://github.com/citelibre/ParticipEZ/raw/main/utils/CiteLibre.svg)

CiteLibre Particip'EZ is CiteLibre's solution that places your citizens at the heart of your local authority's public life, using tools to report incidents on the public space. As it is updated, the solution will be expanded to include tools to launch calls for projects, offer a participatory budgetting solution and connect users to help them build citizen projects...

The current application is a combination of :
- The CiteLibre web application that allows 
  - users to fill forms to report incidents on the public space
  - back office admins to process, transfer, get back to the citizen about the submitted report - no technical skills required
- Its related database that holds a full dataset for you to use/reuse/learn from
- Keycloak that allows a single-sign-on feature that can simulate a Citizen Management System to log in and access his data to pre-fill form fields
- Matomo to keep track and display statistics based on visits
- Elasticsearch and Kibana to index business-related data such as users behaviours to display a decision making tool as a dashboard with graphics
- Mailpit to display all notifications sent to either the users or the civil servants
- SolR to index Lutece-related data

# Overall features
Create step-by-step forms to collect information from the incident report and set your own flow to process them : automatic or manual transfers to technical units, notifications with the users to gather more information based on their reports...

## Control front office display in every details
### Control and organize input fields for a smooth user experience
- Automatic completion of known fields for logged-in users
- Automatic checks to avoid input errors
- Multi-step to space, space out and categorize your fields
- Draft saving for logged-in users

## Use the non-technical admin interface
### Build the best interface to handle your users' requests
- Create a form in just a few clicks
- Fully manage input fields
- Define conditional display rules for more personalized viewing and use
- Do it in steps, and let your logged-in users save their drafts
- Define your workflow to transfer requests to the personnel in charge, inform the user and track the status of requests through to processing.
