# Business Requirements

TITLE: Development of a web-first student equipment and lab-tool sharing platform using React, Node.js, and Supabase for verified university students
TEAM: VisiCore

## Requirements

```
# Requirements Determination

## User Requirements
1. The users can sign up, sign in, and sign out securely using approved university Google accounts.
1.1. The users can review and accept the privacy notice and acceptable-use rules before activating their campus account.
2. Administrators will be able to manage user accounts, staff access, and role assignments across the campus platform.
3. The users can browse and filter available, non-hidden equipment listings by category and coarse campus zone.
3.1. The app will hide lender identity and exact pickup details from unauthenticated guests.
4. The users can create, edit, and close time-limited listings for spare academic and lab equipment using coarse campus zones.
4.1. The app will automatically expire available listings when their available-until time passes unless already borrowed.
5. The users can send, accept, decline, and cancel borrow requests for available equipment listings.
5.1. The app will lock a listing to one accepted borrower and track its handoff status through requested, borrowed, returned, closed, and expired states.
6. The users can record and confirm item returns to close a completed borrow handoff.
7. The users can flag unsafe, inappropriate, or prohibited listings and have moderators review, resolve, dismiss, or hide reported listings.
7.1. The app will keep moderation actions and guideline records internal and hidden from public user profiles.
8. Administrators will be able to configure campus onboarding settings and view privacy-safe aggregate pilot metrics for institutional subscriptions.
8.1. Administrators will be able to manage approved university email domains, item categories, coarse campus zones, prohibited-item rules, and data-retention periods.
8.2. Administrators will be able to view aggregate campus sharing, return-closure, and moderation metrics without exposing individual user activity trails.
---
-1. The app will maintain a consistent, responsive, mobile-first web interface that loads reliably over low-bandwidth connections.
-2. The system will meet web application security verification standards, access-control boundaries, and data-breach notification protocols.
-3. The system will maintain automated database backups, recovery procedures, and restricted infrastructure settings for system administrators.
-4. The app will provide accessible online help, community safety guidelines, and incident-escalation contacts.
-5. The users can access GearDrop through a native Android mobile application.
-6. Administrators will be able to integrate custom university single sign-on, learning management systems, and multi-campus enterprise reporting.
-7. The users can receive real-time status notifications and coordinate pickups through in-app messaging.

## Functional Requirements
1. University Google Authentication: The system shall allow the users to sign up, sign in, and sign out securely using an approved university Google account.
1.1. Privacy and Policy Consent: The system shall allow the users to review and record explicit acceptance of the privacy notice and acceptable-use rules before activating a campus account.
2. User and Role Management: The system shall allow the users to add, edit, deactivate, and assign contributor, moderator, and administrator roles to accounts when authorized as administrators.
3. Listing Catalogue Browsing: The system shall allow the users to browse and filter available, non-hidden equipment listings by item category and coarse campus zone.
3.1. Guest Privacy Masking: The system shall allow the users to view an anonymized listing catalogue as guests while hiding lender identity, contact information, and exact pickup details until sign-in.
4. Equipment Listing Management: The system shall allow the users to create, edit, and close their own time-limited equipment listings with category, title, condition, coarse campus zone, and available-until time.
4.1. Automatic Listing Expiration: The system shall allow the users to rely on automatic expiration of unborrowed listings once their available-until time passes so stale availability is removed.
5. Borrow Request Workflow: The system shall allow the users to send one borrow request with an optional handoff note, cancel a pending request, or accept and decline incoming requests as the listing owner.
5.1. Single-Borrower Listing Lock: The system shall allow the users to track each listing through available, requested, borrowed, returned, closed, and expired states while locking accepted listings to one borrower.
6. Return Confirmation Closure: The system shall allow the users to record and confirm item returns as the lender or borrower to close the borrow handoff cleanly.
7. Listing Flagging: The system shall allow the users to flag unsafe, inappropriate, or prohibited equipment listings with a reason for moderator review.
7. Moderation Queue Resolution: The system shall allow the users to review flagged listings, resolve or dismiss reports, and hide policy-violating listings when authorized as moderators.
7.1. Private Moderation Records: The system shall allow the users to participate without public reputation scores by keeping moderation outcomes and guideline records internal to authorized staff.
8. Campus Subscription Onboarding: The system shall allow the users to provision and manage an institutional campus workspace with policy notices and pilot configuration settings when authorized as administrators.
8.1. Campus Policy and Retention Settings: The system shall allow the users to manage approved university email domains, item categories, coarse campus zones, prohibited-item lists, and data-retention periods when authorized as administrators.
8.2. Aggregate Campus Metrics Dashboard: The system shall allow the users to view privacy-safe aggregate counts of active listings, fulfilled requests, return closures, and resolved flags when authorized as administrators.
```
