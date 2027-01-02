# Study Planner

A CBSE Class 12 Computer Science project using Python, Tkinter and MySQL.

Users register and log in, plan their tasks per subject, run a task-linked study
timer, see weekly reports, and track study progress with automatic priority scoring.

## Files

| File | Purpose |
|---|---|
| `main (1).py` | The complete application: MySQL functions, priority engine, Tkinter screens |
| `setup.sql` | Creates the `StudyPlannerDB` database with all tables (`users`, `tasks`, `study_logs`, `continue_sessions`) |
| `requirements.txt` | Python packages to install (`mysql-connector-python`) |
| `test_study_planner.py` | Automated test suite |

## Setup

1. Start the MySQL server.
2. Run `setup.sql` in MySQL Workbench or the MySQL command line:
   ```sql
   SOURCE setup.sql;
   ```
3. Install the package: `pip install -r requirements.txt`
   (Tkinter comes pre-installed with Python. On Linux: `sudo apt install python3-tk`.)
4. Run: `python "main (1).py"`
5. Type your MySQL root password, then register and log in.

If MySQL uses a different host or user, change `DB_HOST` and `DB_USER` at the top of `main (1).py`.

## Features

### Core
- **User Authentication**: Simple and direct username/password registration and login with user-isolated data
- **Task Management**: Add, edit, delete, complete, and undo tasks with subject, deadline, difficulty, and estimated duration
- **Automatic Priority Scoring**: 60/30/10 weighted model using deadline urgency, task difficulty, and subject study deficit
- **Task-Based Study Timer**: Every study session is linked to a specific task
- **Session Completion Options**: Choose "Finished Task" or "Continue Later" after each session
- **Continue Previous Sessions**: Dashboard showing paused tasks with 48-hour auto-expiry
- **Start Highest Priority Task**: One-click shortcut to study the most urgent task
- **Weekly Study Report**: Comprehensive dashboard with daily/subject breakdowns, Tkinter Canvas bar charts, and insights
- **MySQL Native Storage**: All data (users, tasks, study logs, continue sessions) is stored directly in MySQL

### Priority Engine (60/30/10 Model)
- **60% Deadline × Length Urgency**: Proximity score mapped from days remaining + length score interpolated from minutes + interaction boost
- **30% Difficulty**: Easy (25), Medium (60), Hard (100) scoring
- **10% Subject Deficit**: Workload-aware neglect detection based on task count and estimated minutes
- **Urgency Score Formula**: U = 0.60T + 0.30L + 0.10(TL/100) where T = deadline score & L = estimated task-length score.
- **Priority Score Formula**: 0.60U + 0.30D + 0.10S where U = combined urgency score, D = difficulty score and S = subject deficit score.


### Database
- Direct MySQL storage with foreign keys and CASCADE deletes
- Parameterized SQL queries (`%s`) throughout to prevent SQL injection
- Strict user isolation across all tables and queries

## Class 12 topics covered

- Python functions, loops, dictionaries, lists, exception handling
- Python-MySQL connectivity: `connect`, `cursor`, `execute`, `fetchone`, `fetchall`, `commit`, parameterised queries (`%s`)
- SQL: CREATE, INSERT, SELECT, UPDATE, DELETE, WHERE, ORDER BY, SUM, JOIN, GROUP BY, primary key, foreign key, UNIQUE, INDEX, ENUM, ALTER TABLE
- Stack: the Undo Delete list uses `append` (push) and `pop` (LIFO)
- Event-driven GUI programming with Tkinter / ttk and Canvas graphics
