# EventEase

EventEase is a Blazor WebAssembly application that allows users to view events, register for them, and track attendance. The application demonstrates state management, form validation, and interactive UI components.

## Features

- View upcoming events with details (name, date, location)
- Register for events with validation
- Track attendance for each event
- Login/Logout functionality simulated via `AppState`
- State management to track user sessions
- Popups for login-required actions
- Demonstrates use of services for managing events and registrations

## Development Notes

- Built using Blazor WebAssembly
- Services:
  - `EventService` for managing events
  - `EventRegistrationService` for managing registrations
  - `AppState` for user session tracking
- Popups and modals implemented for login and login-required notifications
- Async methods used to simulate server calls (`Task.Delay`) without a database

## How Copilot Assisted

1. Suggested code for `EventService` and `EventRegistrationService`.
2. Helped implement modals for login and login-required popups.
3. Assisted in wiring up the Registration Form and validation.
4. Provided guidance for structuring pages and routing logic.
5. Suggested best practices for state management and session tracking.

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/USERNAME/REPO.git
