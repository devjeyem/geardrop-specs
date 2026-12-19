# Use Case Model

TITLE: Development of a web-first student equipment and lab-tool sharing platform using React, Node.js, and Supabase for verified university students
TEAM: VisiCore

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate user: Sign in with an approved university Google account
    a. Accept privacy and policy consent
    b. Show authentication error
B. Manage user accounts: Manage accounts, staff access, and role assignments
    c. Assign user roles
C. Browse equipment listings: Filter available listings by category and coarse campus zone
    d. Mask guest listing details
D. Manage equipment listings: Create, edit, and close time-limited item listings
    e. Create equipment listing
    f. Edit equipment listing
    g. Close equipment listing
    h. Expire available listing
E. Process borrow requests: Send, respond to, cancel, and lock borrow requests
    i. Send borrow request
    j. Respond to borrow request
    k. Cancel borrow request
    l. Lock listing to accepted borrower
F. Confirm item return: Record and confirm return to close a borrow handoff
G. Moderate flagged listings: Flag, review, resolve, and hide policy-violating listings
    m. Flag equipment listing
    n. Review moderation report
    o. Hide policy-violating listing
H. Configure campus workspace: Manage onboarding policies, domains, retention, and aggregate metrics
    p. Manage campus policies and domains
    q. View aggregate campus metrics

## Actors
1. Contributor
2. Lender
3. Borrower
4. Guest
5. Moderator
6. Administrator
7. Google Authentication Service

## Generalizations
1 <- {2, 3}

## Communications
2 -> {A, C, D, E, F, G}
3 -> {A, C, E, F, G}
4 -> C
A <- {5, 6, 7}
B <- 6
G <- 5
H <- 6

## Relationships
a <- A
b <- A
B -> c
d <- C
D -> {e, f, g}
h <- D
E -> {i, j, l}
k <- E
G -> {m, n}
o <- G
H -> {p, q}

## Specifications
A:
- pre-condition: The user has a university Google account on an approved campus domain.
- post-condition: The user has an active verified session and recorded policy consent.
- exception: If the email domain is not approved, then show an access-denied message on the sign-in page.
- exception: If the user declines the privacy notice, then show a consent-required message on the consent screen.
B:
- pre-condition: The administrator is signed in with administrative privileges.
- post-condition: The target user account status and role assignment are updated.
- exception: If the role assignment is invalid, then show a validation error on the user management page.
C:
- pre-condition: The visitor opens the campus listing board.
- post-condition: The system displays available non-hidden listings matching the selected filters.
- exception: If no available listings match the filters, then show an empty-results notice on the listing board.
D:
- pre-condition: The lender is signed in with an approved contributor account.
- post-condition: The listing is published, updated, closed, or automatically expired at its available-until time.
- exception: If a required listing field or expiry time is invalid, then show a form error on the listing editor.
E:
- pre-condition: The borrower and lender are signed in and the target listing is available.
- post-condition: The accepted request locks the listing to one borrower and updates its handoff status.
- exception: If the listing is already requested, borrowed, hidden, or expired, then show an unavailable notice on the listing page.
F:
- pre-condition: The listing is in the borrowed state with an active lender and borrower.
- post-condition: Both participants confirm the return and the borrow handoff closes.
- exception: If the user is not a participant of the active borrow, then show an unauthorized notice on the handoff page.
G:
- pre-condition: The contributor or moderator is signed in to the campus platform.
- post-condition: The flag is recorded internally and resolved, dismissed, or hidden without public reputation scores.
- exception: If a report is submitted without a valid reason, then show a required-reason prompt on the report dialog.
H:
- pre-condition: The administrator is signed in to the campus administration panel.
- post-condition: The campus onboarding settings, policies, domains, and retention rules are saved and aggregate metrics are displayed.
- exception: If a domain or retention configuration is invalid, then show a configuration error on the campus settings page.

## Basic flow
A:
1. The user opens the sign-in page. -> The sign-in page loads.
2. The user selects "Sign in with Google". -> The Google Authentication Service verifies the university account.
3. The user accepts the privacy and acceptable-use notice. -> {"The consent record is saved.", "The verified session opens on the listing board."}
B:
1. The administrator opens the user management page. -> The system displays the campus account directory.
2. The administrator selects an account and updates its role or status. -> {"The updated role and status are saved.", "A confirmation banner appears."}
C:
1. The user opens the listing board. -> The system loads available non-hidden listings and masks lender details for guests.
2. The user selects a category and coarse campus zone filter. -> The system refreshes the board with matching listings.
D:
1. The lender opens the listing editor. -> The system displays the equipment listing form with approved categories and campus zones.
2. The lender enters the item title, condition, zone, and available-until time and submits. -> {"The listing is saved as available.", "The expiration timer is scheduled."}
3. The lender edits or closes the listing before it is borrowed. -> The system updates the listing state on the board.
E:
1. The borrower opens an available listing and submits a borrow request with an optional handoff note. -> {"The listing status changes to requested.", "The request appears in the lender queue."}
2. The lender accepts the borrow request. -> {"The listing locks to the accepted borrower.", "The status changes to borrowed with the agreed pickup zone."}
F:
1. The lender or borrower opens the active borrow handoff and marks the item returned. -> The system records the return claim and notifies the other participant on the handoff page.
2. The other participant confirms the return. -> {"The listing status changes to returned.", "The borrow handoff closes."}
G:
1. The contributor opens a listing and submits a flag with a policy reason. -> The system creates an internal moderation report.
2. The moderator opens the moderation queue and reviews the flagged listing. -> The system displays the report details and listing content.
3. The moderator resolves or dismisses the report and hides the listing if required. -> {"The moderation outcome is saved internally.", "Hidden listings are removed from the public board."}
H:
1. The administrator opens the campus settings page. -> The system displays domain allow-lists, categories, campus zones, prohibited items, and retention settings.
2. The administrator saves updated onboarding and policy configurations. -> The system applies the updated campus rules immediately.
3. The administrator opens the pilot metrics view. -> The system displays privacy-safe aggregate counts of listings, requests, returns, and resolved flags.
```
