# JobFlow

A mobile-first prototype for testing job intake, assignment, contractor confirmation, work logging, and project-team review.

## Try it

Open `index.html` in a modern browser, or serve the directory locally:

```sh
python3 -m http.server 8000
```

Visit http://localhost:8000. To try the whole workflow, add a sample job and switch between Project team and Contractor using the role selector. The project team schedules it, the contractor confirms or requests changes, then logs completed work. The project team reviews and verifies it.

## Prototype limits

- Data is saved only in the current browser's local storage. It is not shared across users, browsers, or devices and can be lost when browser data is cleared.
- Role selection is a simulation, not authentication or authorization. Anyone using the browser can switch roles and view all jobs. Do not enter sensitive or real operational data.
- GPS is optional in the prototype. Browser geolocation requires permission and usually HTTPS or localhost. Coordinates are recorded without automatic comparison to a job's address; their accuracy is displayed.
- The audit flags differences between requested and confirmed location, between confirmed and actual location, and actual times outside the confirmed slot. Text location comparison is case-insensitive but otherwise exact. The team must manually assess the work description and any exceptions.
- Photos, notifications, multi-user synchronization, secure access controls, and a server-side audit trail are not implemented.
- Fields and business rules are preliminary and must be confirmed with stakeholders before production use.
