# Smart Parking Allocation (CSP / OR-Tools)

An interactive parking simulator in Python. Vehicles are assigned to parking
spots with Google OR-Tools CP-SAT, a Tkinter window shows the lot and accepts
commands, and SQLite records transactions, allocations, revenue and emergency
preemptions.

The demo lot has 32 spots (4 rows × 8): car, bike, EV and handicap spots,
4 EV chargers and 4 covered spots.

## How allocation works

For each allocation request the solver builds a CP-SAT model with one boolean
variable per allowed vehicle–spot pair.

Hard constraints:

- Each vehicle gets at most one spot; each spot gets at most one vehicle.
- Spot type must match the vehicle (handicap → handicap spot, bike → bike
  spot, EV that needs charging → EV spot with a charger, car → car or EV
  spot, VIP/emergency → any spot).
- A spot reserved for another vehicle is not offered.
- At most 4 vehicles that need charging are assigned to charger spots at once
  (the demo lot has exactly 4 charger spots, so this rarely binds).

Objective (minimised): distance cost + estimated fee − priority bonus −
reservation bonus − proximity bonus (VIP/handicap near row 0) − covered-spot
bonus in rain/storm, plus a large penalty for leaving a vehicle unassigned.
The priority bonus is the same for every spot, so priority mainly affects
who gets left unassigned, not which spot a vehicle gets.

Emergency vehicles are handled before the solver: they take a free row-0
spot, or preempt the lowest-priority vehicle parked in row 0. If no row-0
spot can be freed, the emergency vehicle is left unassigned even if other
rows are free.

Fees are `base_price × minutes × vehicle modifier × occupancy multiplier`
(multiplier 1.0–2.0 as the lot fills). Base prices are 5 (car), 2 (bike),
7 (EV) and 3 (handicap) per minute, so treat amounts as simulator units, not
real prices. The departure fee uses actual parked minutes (minimum 1).

## Run

Needs Python with Tkinter available (on some systems Tkinter comes from the
OS, not pip) and a display — there is no headless or CLI-only mode; the
command interpreter runs inside the GUI window.

```sh
python -m pip install -r requirements.txt
python smart_parking.py
```

`requirements.txt` pins OR-Tools to the 9.x API (`ortools>=9.10,<10`).
Running the app creates a local `parking_lot.db` (already gitignored).

Example commands in the GUI command box (`help` lists all):

```
add V1 car 15m
add V2 ev charge 30m
add V3 vip 30m priority=9
weather rain
alloc
status
reserve S3 V4
depart V1
history 20
```

Vehicle types: `car`, `bike`, `ev`, `handicap`, `emergency`, `vip`.
Weather: `clear`, `rain`, `storm`. Durations are in minutes; vehicles are
auto-departed once their duration passes, checked when the GUI refreshes or
on `alloc`/`status`.

## Repository structure

```
├── smart_parking.py   # everything: types, SQLite manager, lot state,
│                      # CP-SAT solver, command interpreter, Tkinter GUI
├── docs/
│   ├── report.pdf         # project report
│   └── presentation.pptx  # project presentation
├── requirements.txt
└── README.md
```

## Limitations

- No automated tests in the repo, and no LICENSE file yet.
- Everything is in one file, and Tkinter is imported at the top, so the
  solver cannot be imported or tested without Tkinter installed.
- Reservations have no expiry and can be overwritten; a reserved spot is a
  bonus in the objective, not a guarantee the vehicle gets that spot.
- The `requested_arrival`/`requested_departure` time-window fields exist on
  vehicles but are never set by the GUI or used by the solver.
- Parking state is not restored on restart: transactions and revenue persist
  in SQLite, but who is parked where does not.
