# The Need

Harmony requires a scheduling application that allows providers and Harmony's customers to work together to fill shift schedules.

Current environment - Harmony has very manual process for populating shift schedules. It is currently using a combination of text messages, google spreadsheets and the homebase scheduling application. 

## Current Process Flow

1. Harmony account manager sends text reminders to providers to remind the provider to send their availability.
1. Provider sends a text message with their availability for the month.
1. Harmony account manager documents the availability of a provider on a google spreadsheet.
1. Harmony account manager provides customer with a spreadsheet to confirm their need for the month.
1. Customer completes the spreadsheet documenting their need.
1. Harmony account manager matches the availability to the need
1. Harmony account manager sends the completed spreadsheet to the customer for confirmation. 
1. Once the harmony account manager receives confirmation the shifts are documented in t Homebase which notifies the provider.

## Issues

1. Very manual and prone to human error.
1. Time consuming
1. Lack of real-time updates / notifications

## Desired Process

1. Provider receives a notification to update their availability for the upcoming month.
1. Provider logs into the application to enter their availability for the upcoming month(s).
1. Customer lists their need staffing needs for the upcoming month.
1. Customer and providers will attempt to match availability to needs. 
1. Customers will only see the providers that have privileges at their hospital. 
1. Customers will not be able to the scheduling at other institutions.
1. Customers will be able to send messages to providers to confirm availability. 
1. Provider cannot adjust shift
1. Once shifts are confirmed they will be sent to Homebase

### Questions
1. Do customers and providers need to communicate in the application beyond listing needs and availability and confirming both?
1. Can your customers use homebase to create their shifts? If so, then we can pull the list of available shifts from Homebase 
1. Do multiple people from your customers need access to the app or only the chief?
1. Are their different types of user roles for Harmony e.g., Owner can see everything, and an account manager can only see the accounts they are allowed to see?
1. Can providers opt out of receiving notifications to update their availability?

# Roles

1. Harmony Admin - Administers the application.
1. Harmony Account Manager - Is allowed to manage the accounts they are responsible for.
1. Provider - Manages their own shift schedule and availability.
1. Customer / Account - Manages their institution's needs.

# Requirements

## For Providers
1.  Providers receive an invitation to create a login
1.  Providers can create login to the application.
1.  Providers can login to the application
1.  Providers can reset their login if they forget their credentials.
1.  Providers can document their availability.
1.  Providers can receive a notification to update their availability monthly - Can they opt out of this?
1.  Providers can see calendars from only the institutions where they have privileges.
1.  Providers can not adjust an institutions available time.
1.  Providers can select to shifts at an institution to fill.
1.  Providers can send a message to customers - Is this necessary? See questions.
1.  Providers can confirm their shift selection? - Is this necessary? How does it differ from the initial selection? Is there an additional button or control that the provider must select to confirm? What happens if they don't?


## For Customers

1. Customers can receive an invitation to create a login.
1. Customers can create a login to the application.
1. Customers can login to the application.
1. Customers can reset their login if they forget their credentials.
1. Customers can only see their institutions schedule.
1. Customers can create, edit, delete shifts for their institutions schedule.
1. Customers can send a message to providers - Is this necessary? See questions?

## For Harmony
1. Harmony users can login.
1. Harmony users can reset their login if they forget their credentials.
1. Harmony admin users can invite other users to use the application. This is based on the user role, see roles.
1. Harmony admin users can create accounts / customers.
1. Harmony admin users can create logins for accounts / customers.
1. Harmony admin users can remove access for any user.
1. Harmony admin users can create account managers.
1. Harmony admin users can assign accounts to account managers.
1. Harmony admin users can remove accounts from account managers.
1. Harmony admin users can see the schedules of all accounts.
1. Harmony admin users can run reports for all accounts.
1. Harmony account managers can see the schedules of the accounts they are assigned.
1. Harmony account managers can run reports for the accounts they are assigned.
1. Harmony admin users can run reports for all providers.
1. Harmony amin users can run general reports spanning accounts and n

## General requirements

1. Confirmed shifts will be published on Homebase - TBD - The Homebase API is fairly.
1. Desktop and Mobile application for Providers and Customers / Accounts. 
1. Mobile application must be available in the iOS and Android app stores.
1. Desktop (web application) for Harmony users.

