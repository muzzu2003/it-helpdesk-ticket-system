# IT Helpdesk Ticket System

A lightweight, Python Flask-based IT helpdesk ticket management system that uses SQLite for local data storage.

## Overview

The project is intended for small teams or local deployments that need a simple way to track support requests and ticket information. It focuses on keeping helpdesk operations straightforward and easy to run without external infrastructure.

## Intended Features

- Create and manage IT helpdesk tickets
- Track ticket details and support status
- Store ticket data in a lightweight SQLite database
- Run locally with a Python and Flask web application

> The repository currently contains project documentation. Application source code and a database initialization script may be added as implementation progresses.

## Technology

- Python
- Flask
- SQLite

## Requirements

- Python 3.8 or later
- `pip` for installing Python packages

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/muzzu2003/it-helpdesk-ticket-system.git
   cd it-helpdesk-ticket-system
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

   On Windows, activate the environment with:

   ```bash
   .venv\Scripts\activate
   ```

3. Install the Flask dependency:

   ```bash
   pip install Flask
   ```

4. Once the application entry point is added, start it with the command documented alongside the source code (commonly `python app.py`) and open the local URL shown in the terminal.

## Data Storage

The system is designed to use SQLite, so deployment does not require a separate database server. The database file should remain private and excluded from version control when the application is implemented.

## Project Structure

```text
it-helpdesk-ticket-system/
└── README.md
```

The structure will expand as application modules, templates, static assets, tests, and database setup are added.

## Contributing

Contributions are welcome. Before submitting a change:

1. Keep the implementation lightweight and easy to run locally.
2. Add tests for ticket-management behavior when application code is introduced.
3. Document setup and configuration changes in the README.
4. Do not commit local databases, secrets, virtual environments, or generated files.

## License

No license has been selected yet. Until a license is added, repository contents are not explicitly available for reuse or redistribution.
