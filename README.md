# Smart Parking Allocation (CSP / OR-Tools)

Interactive parking simulator that assigns vehicles to spaces with Google OR-Tools CP-SAT: distance, price and priority objectives, EV charger constraints, reservations and emergency preemption, with a Tkinter GUI and SQLite history.

## Results

A headless SQLite/CP-SAT allocation check passes (OR-Tools 9.15.6755, Python 3.13.9).

## Tech

Python, OR-Tools CP-SAT, Tkinter, SQLite

---

# Smart Parking Allocation

An interactive parking simulator that uses Google OR-Tools CP-SAT to assign vehicles to parking spaces. A Tkinter interface displays parking state, and SQLite records transaction history.

## Implemented components

- Vehicle and space types, reservations and timed departures.
- Allocation objectives involving distance, price and vehicle priority.
- EV charger constraints, weather preferences and emergency preemption logic.
- A local graphical interface and SQLite transaction records.

These describe source-code capabilities; they are not a claim that all scenarios have been validated.

## Local setup

Use a Python environment with Tkinter available. Install OR-Tools:

```sh
python -m pip install -r requirements.txt
python FAI.py
```

OR-Tools is constrained to the 9.x API used by the solver. A headless SQLite/CP-SAT allocation check passed with OR-Tools 9.15.6755 and Python 3.13.9. The interactive GUI and hardware-independent timing behavior still need a manual session. On some platforms Tkinter is installed through the operating system rather than pip.

## Structure

`FAI.py` contains the data types, SQLite database manager, parking state, allocation solver, command interpreter and GUI. `report1.pdf` and `FAI.pptx` contain supporting project material.

The demonstration creates a local `parking_lot.db`. Keep personal runtime database files outside version control.

## Validation and next steps

Add a screenshot and a sample session using the interpreter's help command. Test incompatible spaces, reservation conflicts, charger limits, emergency preemption, departure fees and reopening the database. Explain the pricing units and distinguish hard constraints from preferences in the solver objective.
