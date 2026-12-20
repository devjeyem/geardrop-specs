# Project Estimation (COSMIC)

TITLE: Development of a web-first student equipment and lab-tool sharing platform using React, Node.js, and Supabase for verified university students
TEAM: VisiCore

## Estimate

```
# Project Estimation (Target)
GearDrop

## Data List
Data Group
Google Accounts
User Accounts
Equipment Listings
Borrow Requests
Moderation Reports
Campus Workspace Settings

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate user,Sign up with Google,Back-end,User submits Google sign-up,Contributor
Authenticate user,Sign in with Google,Back-end,User submits Google sign-in,Contributor
Authenticate user,Sign out of session,Back-end,User requests sign-out,Contributor
Authenticate user: Accept privacy and policy consent,Record policy consent,Back-end,User submits policy acceptance,Contributor
Authenticate user: Show authentication error,Display authentication error,Front-end (Web),Authentication or consent check fails,Contributor
Manage user accounts,View user account directory,Back-end,Administrator opens user directory,Administrator
Manage user accounts,Add user account,Back-end,Administrator submits new account,Administrator
Manage user accounts,Edit user account,Back-end,Administrator submits account edits,Administrator
Manage user accounts,Deactivate user account,Back-end,Administrator deactivates account,Administrator
Manage user accounts: Assign user roles,Assign user role,Back-end,Administrator assigns account role,Administrator
Browse equipment listings,Filter available listings,Back-end,User selects listing filters,Contributor
Browse equipment listings: Mask guest listing details,Retrieve masked guest listings,Back-end,Guest opens listing board,Guest
Manage equipment listings,Load lender listings,Back-end,Lender opens listing editor,Lender
Manage equipment listings: Create equipment listing,Create equipment listing,Back-end,Lender submits new listing,Lender
Manage equipment listings: Edit equipment listing,Edit equipment listing,Back-end,Lender submits listing edits,Lender
Manage equipment listings: Close equipment listing,Close equipment listing,Back-end,Lender closes listing,Lender
Manage equipment listings: Expire available listing,Expire overdue listings,Back-end,Available-until time elapses,System Clock
Process borrow requests,View borrow request queue,Back-end,Lender or borrower opens request queue,Lender
Process borrow requests: Send borrow request,Submit borrow request,Back-end,Borrower submits borrow request,Borrower
Process borrow requests: Respond to borrow request,Accept borrow request,Back-end,Lender accepts borrow request,Lender
Process borrow requests: Respond to borrow request,Decline borrow request,Back-end,Lender declines borrow request,Lender
Process borrow requests: Cancel borrow request,Cancel borrow request,Back-end,Borrower cancels pending request,Borrower
Process borrow requests: Lock listing to accepted borrower,Lock accepted listing,Back-end,Borrow request is accepted,Lender
Confirm item return,Claim item return,Back-end,Participant marks item returned,Borrower
Confirm item return,Confirm item return,Back-end,Other participant confirms return,Lender
Moderate flagged listings,View moderation queue,Back-end,Moderator opens moderation queue,Moderator
Moderate flagged listings: Flag equipment listing,Submit listing flag,Back-end,Contributor flags equipment listing,Contributor
Moderate flagged listings: Review moderation report,Resolve moderation report,Back-end,Moderator resolves report,Moderator
Moderate flagged listings: Review moderation report,Dismiss moderation report,Back-end,Moderator dismisses report,Moderator
Moderate flagged listings: Hide policy-violating listing,Hide flagged listing,Back-end,Moderator hides policy-violating listing,Moderator
Configure campus workspace,Provision campus workspace,Back-end,Administrator creates campus workspace,Administrator
Configure campus workspace,Update campus policy notices,Back-end,Administrator saves policy notices,Administrator
Configure campus workspace: Manage campus policies and domains,Update approved email domains,Back-end,Administrator saves email domains,Administrator
Configure campus workspace: Manage campus policies and domains,Update item categories,Back-end,Administrator saves item categories,Administrator
Configure campus workspace: Manage campus policies and domains,Update coarse campus zones,Back-end,Administrator saves campus zones,Administrator
Configure campus workspace: Manage campus policies and domains,Update prohibited-item rules,Back-end,Administrator saves prohibited items,Administrator
Configure campus workspace: Manage campus policies and domains,Update data-retention periods,Back-end,Administrator saves retention settings,Administrator
Configure campus workspace: View aggregate campus metrics,View aggregate campus metrics,Back-end,Administrator opens pilot metrics view,Administrator

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate user,Sign up with Google,Entry,Google Accounts
Authenticate user,Sign up with Google,Read,Campus Workspace Settings
Authenticate user,Sign up with Google,Write,User Accounts
Authenticate user,Sign up with Google,Exit,User Accounts
Authenticate user,Sign in with Google,Entry,Google Accounts
Authenticate user,Sign in with Google,Read,Campus Workspace Settings
Authenticate user,Sign in with Google,Read,User Accounts
Authenticate user,Sign in with Google,Exit,User Accounts
Authenticate user,Sign out of session,Entry,User Accounts
Authenticate user,Sign out of session,Exit,User Accounts
Authenticate user: Accept privacy and policy consent,Record policy consent,Entry,User Accounts
Authenticate user: Accept privacy and policy consent,Record policy consent,Read,Campus Workspace Settings
Authenticate user: Accept privacy and policy consent,Record policy consent,Write,User Accounts
Authenticate user: Accept privacy and policy consent,Record policy consent,Exit,User Accounts
Authenticate user: Show authentication error,Display authentication error,Entry,User Accounts
Authenticate user: Show authentication error,Display authentication error,Read,Campus Workspace Settings
Authenticate user: Show authentication error,Display authentication error,Exit,User Accounts
Manage user accounts,View user account directory,Entry,User Accounts
Manage user accounts,View user account directory,Read,User Accounts
Manage user accounts,View user account directory,Exit,User Accounts
Manage user accounts,Add user account,Entry,User Accounts
Manage user accounts,Add user account,Write,User Accounts
Manage user accounts,Add user account,Exit,User Accounts
Manage user accounts,Edit user account,Entry,User Accounts
Manage user accounts,Edit user account,Read,User Accounts
Manage user accounts,Edit user account,Write,User Accounts
Manage user accounts,Edit user account,Exit,User Accounts
Manage user accounts,Deactivate user account,Entry,User Accounts
Manage user accounts,Deactivate user account,Read,User Accounts
Manage user accounts,Deactivate user account,Write,User Accounts
Manage user accounts,Deactivate user account,Exit,User Accounts
Manage user accounts: Assign user roles,Assign user role,Entry,User Accounts
Manage user accounts: Assign user roles,Assign user role,Read,User Accounts
Manage user accounts: Assign user roles,Assign user role,Write,User Accounts
Manage user accounts: Assign user roles,Assign user role,Exit,User Accounts
Browse equipment listings,Filter available listings,Entry,Equipment Listings
Browse equipment listings,Filter available listings,Read,Campus Workspace Settings
Browse equipment listings,Filter available listings,Read,Equipment Listings
Browse equipment listings,Filter available listings,Read,User Accounts
Browse equipment listings,Filter available listings,Exit,Equipment Listings
Browse equipment listings: Mask guest listing details,Retrieve masked guest listings,Entry,Equipment Listings
Browse equipment listings: Mask guest listing details,Retrieve masked guest listings,Read,Campus Workspace Settings
Browse equipment listings: Mask guest listing details,Retrieve masked guest listings,Read,Equipment Listings
Browse equipment listings: Mask guest listing details,Retrieve masked guest listings,Exit,Equipment Listings
Manage equipment listings,Load lender listings,Entry,Equipment Listings
Manage equipment listings,Load lender listings,Read,Campus Workspace Settings
Manage equipment listings,Load lender listings,Read,Equipment Listings
Manage equipment listings,Load lender listings,Exit,Equipment Listings
Manage equipment listings: Create equipment listing,Create equipment listing,Entry,Equipment Listings
Manage equipment listings: Create equipment listing,Create equipment listing,Read,Campus Workspace Settings
Manage equipment listings: Create equipment listing,Create equipment listing,Read,User Accounts
Manage equipment listings: Create equipment listing,Create equipment listing,Write,Equipment Listings
Manage equipment listings: Create equipment listing,Create equipment listing,Exit,Equipment Listings
Manage equipment listings: Edit equipment listing,Edit equipment listing,Entry,Equipment Listings
Manage equipment listings: Edit equipment listing,Edit equipment listing,Read,Campus Workspace Settings
Manage equipment listings: Edit equipment listing,Edit equipment listing,Read,Equipment Listings
Manage equipment listings: Edit equipment listing,Edit equipment listing,Write,Equipment Listings
Manage equipment listings: Edit equipment listing,Edit equipment listing,Exit,Equipment Listings
Manage equipment listings: Close equipment listing,Close equipment listing,Entry,Equipment Listings
Manage equipment listings: Close equipment listing,Close equipment listing,Read,Equipment Listings
Manage equipment listings: Close equipment listing,Close equipment listing,Write,Equipment Listings
Manage equipment listings: Close equipment listing,Close equipment listing,Exit,Equipment Listings
Manage equipment listings: Expire available listing,Expire overdue listings,Entry,Equipment Listings
Manage equipment listings: Expire available listing,Expire overdue listings,Read,Equipment Listings
Manage equipment listings: Expire available listing,Expire overdue listings,Write,Equipment Listings
Process borrow requests,View borrow request queue,Entry,Borrow Requests
Process borrow requests,View borrow request queue,Read,Borrow Requests
Process borrow requests,View borrow request queue,Read,Equipment Listings
Process borrow requests,View borrow request queue,Read,User Accounts
Process borrow requests,View borrow request queue,Exit,Borrow Requests
Process borrow requests: Send borrow request,Submit borrow request,Entry,Borrow Requests
Process borrow requests: Send borrow request,Submit borrow request,Read,Equipment Listings
Process borrow requests: Send borrow request,Submit borrow request,Read,User Accounts
Process borrow requests: Send borrow request,Submit borrow request,Write,Borrow Requests
Process borrow requests: Send borrow request,Submit borrow request,Write,Equipment Listings
Process borrow requests: Send borrow request,Submit borrow request,Exit,Borrow Requests
Process borrow requests: Respond to borrow request,Accept borrow request,Entry,Borrow Requests
Process borrow requests: Respond to borrow request,Accept borrow request,Read,Borrow Requests
Process borrow requests: Respond to borrow request,Accept borrow request,Write,Borrow Requests
Process borrow requests: Respond to borrow request,Accept borrow request,Exit,Borrow Requests
Process borrow requests: Respond to borrow request,Decline borrow request,Entry,Borrow Requests
Process borrow requests: Respond to borrow request,Decline borrow request,Read,Borrow Requests
Process borrow requests: Respond to borrow request,Decline borrow request,Write,Borrow Requests
Process borrow requests: Respond to borrow request,Decline borrow request,Write,Equipment Listings
Process borrow requests: Respond to borrow request,Decline borrow request,Exit,Borrow Requests
Process borrow requests: Cancel borrow request,Cancel borrow request,Entry,Borrow Requests
Process borrow requests: Cancel borrow request,Cancel borrow request,Read,Borrow Requests
Process borrow requests: Cancel borrow request,Cancel borrow request,Write,Borrow Requests
Process borrow requests: Cancel borrow request,Cancel borrow request,Write,Equipment Listings
Process borrow requests: Cancel borrow request,Cancel borrow request,Exit,Borrow Requests
Process borrow requests: Lock listing to accepted borrower,Lock accepted listing,Entry,Equipment Listings
Process borrow requests: Lock listing to accepted borrower,Lock accepted listing,Read,Borrow Requests
Process borrow requests: Lock listing to accepted borrower,Lock accepted listing,Write,Equipment Listings
Process borrow requests: Lock listing to accepted borrower,Lock accepted listing,Exit,Equipment Listings
Confirm item return,Claim item return,Entry,Borrow Requests
Confirm item return,Claim item return,Read,Borrow Requests
Confirm item return,Claim item return,Read,User Accounts
Confirm item return,Claim item return,Write,Borrow Requests
Confirm item return,Claim item return,Exit,Borrow Requests
Confirm item return,Confirm item return,Entry,Borrow Requests
Confirm item return,Confirm item return,Read,Borrow Requests
Confirm item return,Confirm item return,Read,User Accounts
Confirm item return,Confirm item return,Write,Borrow Requests
Confirm item return,Confirm item return,Write,Equipment Listings
Confirm item return,Confirm item return,Exit,Borrow Requests
Moderate flagged listings,View moderation queue,Entry,Moderation Reports
Moderate flagged listings,View moderation queue,Read,Moderation Reports
Moderate flagged listings,View moderation queue,Read,Equipment Listings
Moderate flagged listings,View moderation queue,Read,User Accounts
Moderate flagged listings,View moderation queue,Exit,Moderation Reports
Moderate flagged listings: Flag equipment listing,Submit listing flag,Entry,Moderation Reports
Moderate flagged listings: Flag equipment listing,Submit listing flag,Read,Equipment Listings
Moderate flagged listings: Flag equipment listing,Submit listing flag,Read,User Accounts
Moderate flagged listings: Flag equipment listing,Submit listing flag,Write,Moderation Reports
Moderate flagged listings: Flag equipment listing,Submit listing flag,Exit,Moderation Reports
Moderate flagged listings: Review moderation report,Resolve moderation report,Entry,Moderation Reports
Moderate flagged listings: Review moderation report,Resolve moderation report,Read,Moderation Reports
Moderate flagged listings: Review moderation report,Resolve moderation report,Read,Equipment Listings
Moderate flagged listings: Review moderation report,Resolve moderation report,Write,Moderation Reports
Moderate flagged listings: Review moderation report,Resolve moderation report,Exit,Moderation Reports
Moderate flagged listings: Review moderation report,Dismiss moderation report,Entry,Moderation Reports
Moderate flagged listings: Review moderation report,Dismiss moderation report,Read,Moderation Reports
Moderate flagged listings: Review moderation report,Dismiss moderation report,Write,Moderation Reports
Moderate flagged listings: Review moderation report,Dismiss moderation report,Exit,Moderation Reports
Moderate flagged listings: Hide policy-violating listing,Hide flagged listing,Entry,Equipment Listings
Moderate flagged listings: Hide policy-violating listing,Hide flagged listing,Read,Moderation Reports
Moderate flagged listings: Hide policy-violating listing,Hide flagged listing,Write,Equipment Listings
Moderate flagged listings: Hide policy-violating listing,Hide flagged listing,Exit,Equipment Listings
Configure campus workspace,Provision campus workspace,Entry,Campus Workspace Settings
Configure campus workspace,Provision campus workspace,Write,Campus Workspace Settings
Configure campus workspace,Provision campus workspace,Exit,Campus Workspace Settings
Configure campus workspace,Update campus policy notices,Entry,Campus Workspace Settings
Configure campus workspace,Update campus policy notices,Read,Campus Workspace Settings
Configure campus workspace,Update campus policy notices,Write,Campus Workspace Settings
Configure campus workspace,Update campus policy notices,Exit,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update approved email domains,Entry,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update approved email domains,Read,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update approved email domains,Write,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update approved email domains,Exit,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update item categories,Entry,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update item categories,Read,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update item categories,Write,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update item categories,Exit,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update coarse campus zones,Entry,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update coarse campus zones,Read,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update coarse campus zones,Write,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update coarse campus zones,Exit,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update prohibited-item rules,Entry,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update prohibited-item rules,Read,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update prohibited-item rules,Write,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update prohibited-item rules,Exit,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update data-retention periods,Entry,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update data-retention periods,Read,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update data-retention periods,Write,Campus Workspace Settings
Configure campus workspace: Manage campus policies and domains,Update data-retention periods,Exit,Campus Workspace Settings
Configure campus workspace: View aggregate campus metrics,View aggregate campus metrics,Entry,Campus Workspace Settings
Configure campus workspace: View aggregate campus metrics,View aggregate campus metrics,Read,Equipment Listings
Configure campus workspace: View aggregate campus metrics,View aggregate campus metrics,Read,Borrow Requests
Configure campus workspace: View aggregate campus metrics,View aggregate campus metrics,Read,Moderation Reports
Configure campus workspace: View aggregate campus metrics,View aggregate campus metrics,Exit,Equipment Listings
Configure campus workspace: View aggregate campus metrics,View aggregate campus metrics,Exit,Borrow Requests
Configure campus workspace: View aggregate campus metrics,View aggregate campus metrics,Exit,Moderation Reports
```
