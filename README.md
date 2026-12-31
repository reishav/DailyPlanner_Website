# Daily Planner Website

A daily task planner web app built with PHP, with session-based login and task management.

## Features
- Register / login / logout with PHP sessions
- Add tasks with title, description, date, time, priority (high / medium / low) and category (work / health / personal)
- Mark tasks as completed and organise the day at a glance
- Sample tasks preloaded so the planner is usable immediately after login

## Tech stack
- PHP (sessions, JSON responses for actions)
- HTML, CSS, JavaScript frontend in a single `planner.php`

## How to run
Serve the folder with any PHP server, for example:

```bash
php -S localhost:8000
```

Then open `http://localhost:8000/planner.php` in a browser.
