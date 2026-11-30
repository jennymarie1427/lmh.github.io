# Liloan Medical Hospital

Final project for AP 6. Visitors can browse departments and doctors, request an appointment, and get an online queue number they can track on a live "Now Serving" board. Everything is in one `index.html` file built with HTML, CSS and vanilla JavaScript, with no frameworks or server.

**Live site:** https://jennymarie1427.github.io/lmh.github.io/

## Features

- See a greeting based on the time of day, a live clock, and whether the outpatient clinics are open.
- Click a department to see its doctors. Search doctors by name, filter by department, and sort by name or years of experience.
- Request an appointment with a form that checks the name, email, PH mobile number, date and time.
- Get a queue ticket for General Consultation, Priority Lane, Laboratory or Pharmacy. Each ticket shows its number, window, people ahead, estimated wait and a reminder.
- Watch the Now Serving board and use "Call next" to move each line forward.
- Browse today's queue in a table with 5 rows per page, filtered by Waiting, Being served or Done.

The queue is saved in the browser with `localStorage` and starts over every day with 15 demo patients. All names and records are fictional.

## JavaScript Topics

The script in [`index.html`](index.html) is split into four labeled parts: **Part 1: Data**, **Part 2: Factory**, **Part 3: Singleton** and **Part 4: App**.

| Topic | Where | How it is used |
| --- | --- | --- |
| 1. Arrays | `departments`, `doctors`, `faqs`, `demoPatients` (Part 1); `showDoctors()`, `showQueueTable()` (Part 4) | `filter()` powers the doctor search and queue filters, `sort()` orders doctors and tickets, `map()` builds the cards and table rows, `find()` looks up a ticket, `slice()` splits the table into pages, and `reduce()` counts the tickets. |
| 2. Objects | `hospitalInfo`, `ticketTypes` (Part 1) | `hospitalInfo` holds the hospital details and has methods that use `this`, such as `isClinicOpen()`. `ticketTypes` stores the window, code prefix and minutes per patient for each queue line. |
| 3. Functions | Part 4 | Named functions like `validateBooking()` and `handleGetTicket()` run the page. `createCounter(start = 0)` uses a default parameter and a closure. `formatDate` and `formatMinutes` are arrow functions. |
| 4. Factory Pattern | `TicketFactory.createTicket()` (Part 2) | Builds every queue ticket from its type, giving it a code like `P-004`, its window, a reminder for that line, and methods like `estimateWait()`. |
| 5. JavaScript Basics (Variables) | Top of Part 1 | `const` holds fixed values like `hospitalName` and `rowsPerPage`. `let` holds values that change, like `selectedDepartment`, `queueFilter` and `queuePage`. |
| 6. Singleton Pattern | `QueueManager.getInstance()` (Part 3) | Creates one shared queue in a private scope and always returns that same object. Giving out numbers, calling the next patient and saving all go through it, so two parts of the page can never hand out the same number. |
