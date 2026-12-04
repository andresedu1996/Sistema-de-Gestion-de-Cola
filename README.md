# Priority Queue Management | React & Firestore

Academic data structures project modeling patient registration, appointments and a priority-based waiting list. Use synthetic data only; this is not a production medical system.

## Features

- Patient records with generated record numbers.
- Appointment scheduling by area, doctor, date, time and priority.
- Real-time waiting list sorted by priority and appointment time.
- Appointment editing and attended-state transition.
- Doctor directory and history navigation using an in-memory doubly linked list.
- Required-field validation and basic error handling.

## Technology

React 19, Vite, Bootstrap, React Icons and Firebase Firestore.

## Local setup

```bash
npm ci
npm run dev
npm run lint
npm run build
```

Configure your own authorized Firebase development project using VITE_FIREBASE_* environment variables. Use synthetic records. See [configuration cleanup PR #9](../../pull/9) before merging the proposed environment changes.

## Data structures

Firestore collections: pacientes, citas, doctores and counters/pacientes. The waiting list sorts by high, medium and low priority, then date/time. History traversal models a doubly linked list; appointments transition from en_espera to atendido.

## Suggested validation

Register a synthetic patient, schedule an appointment, verify priority ordering, edit the appointment, mark it attended, and check the history navigation. Review Firestore access rules before deploying. No current test execution or production availability is claimed.
