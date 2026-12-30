# Security Architecture

## Components
1. User interface: HTML/CSS dashboard.
2. Input: text area accepts user-provided log lines.
3. Parser: JavaScript validates each line against the documented format.
4. Rule engine: counts failed-login messages per source IP and ERROR/CRITICAL events.
5. Presentation: displays counts, alerts, searchable event table.
6. Export: creates a CSV file locally in the browser.

## Data flow
User-pasted log text -> local parser -> in-memory event list -> rule checks -> dashboard/table -> optional local CSV download.

## Security and privacy controls
- No backend, database, external API, or network scanning.
- Data stays in the current browser page; clearing or reloading the page removes it.
- HTML output is escaped before inserting log values into the table.
- Use sanitized and authorized logs only.
- Do not use this prototype as the sole basis for security decisions.

## Scope
The project demonstrates basic defensive log review. It does not authenticate users, store logs persistently, detect every attack, or provide real-time monitoring.
