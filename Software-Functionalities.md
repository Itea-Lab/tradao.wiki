# Software Functionality Checklist

## Frontend (SvelteKit)

- Global
  - Colour palette
- Home page: No plan until advised
  - [x] Redirect to Browse events page
  - [ ] Consider: Redirect to ITea Lab's portfolio page
  - [x] Responsive => No need for now
- Browse events page:
  - [x] Title: Upcoming events
  - [x] Fetch community events from database
  - [x] `EventCard` component
    - Horizontal flexbox layout
    - Display title
    - Display date
    - Display location
    - Display thumbnail image
    - Register button to Event details page
  - [x] Pagination: 5 events per "page"
  - [x] Search by title
  - [x] Search by description
  - [x] Filter by category
  - [ ] Filter by start date
  - Responsive:
    - [x] `EventCard` component to vertical flexbox layout on mobile
- Event details page:
  - [x] Route parameter
  - [x] Grid layout
  - [x] Display thumbnail image
  - [x] Display location
    - [x] Display room
    - [x] Embed Google Maps view
      - [x] Hardcoded: Swinburne HCMC campus
      - [ ] Variable: Requires change to database table
  - [x] Display title
  - [x] Display start and end time
  - [x] Display host name and email
  - [x] Display description
  - Registration form:
    - Full name
    - Email address
    - Academic year
    - Field of study
    - Major
    - Confirmation
  - Responsive:
    - [x] Grid layout to vertical flexbox layout on mobile

## Backend (Supabase)

- `get-ticket` edge function:
  - [x] Input ticket ID via query parameter
    - 400 if input is missing
  - [x] Use `ticket_with_event_details` SQL view to lookup the required ticket
    - 500 if an error occured
    - 404 if returned no result
  - [ ] Google Wallet API: POST pass class if not exist
  - [ ] Prepare a pass object
  - [ ] Google Wallet API: POST pass object, get object ID
  - [ ] Prepare and sign a JWT
  - Return JSON object
    - [x] `ticket`
    - [x] `event`
    - [ ] `saveURL`
- `manage-tickets` edge function:
  - [x] GET => Return event tickets uploaded to Google Wallet
- `login` edge function: unplanned

## Database (Supabase)

- `community_events` table
  - [x] Definition
  - [x] Row-level security
  - [x] Sample/Mock/Dummy/Seed data
- `event_tickets` table
  - [x] Definition
  - [x] Row-level security
- [x] `upcoming_events` SQL view
- [x] `ticket_with_event_details` SQL view
- [ ] `create_event` SQL function
- [x] `create_event_ticket` SQL function
