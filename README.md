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
| 1. Arrays | • **Part 1:** `departments`, `doctors`, `timeSlots`, `faqs`, `demoPatients`, `demoRequests`<br>• **Part 3:** `getStats()`<br>• **Part 4:** `showDoctors()`, `showQueueTable()` | • `filter()` powers the doctor search and the queue filters<br>• `sort()` orders the doctors and the tickets<br>• `map()` builds the cards and table rows<br>• `find()` looks up a ticket<br>• `slice()` splits the table into pages of 5<br>• `reduce()` counts waiting, serving and done tickets |
| 2. Objects | • **Part 1:** `hospitalInfo`, `ticketTypes`<br>• **Part 2:** ticket objects made by `createTicket()` | • `hospitalInfo` holds the hospital's name, address, phone and hours<br>• Its methods use `this`: `getDialNumber()`, `isClinicOpen()`<br>• `ticketTypes` stores the window, code prefix and minutes per patient for each queue line<br>• Each ticket has its own methods: `getShortName()`, `estimateWait()` |
| 3. Functions | • **Part 4 helpers:** `icon()`, `escapeHTML()`, `getValue()`, `getDateFromToday()`, `getToday()`, `formatDate`, `formatMinutes`, `getGreeting()`, `createCounter()`<br>• **Part 4 page info:** `showClock()`, `showHospitalInfo()`<br>• **Part 4 doctors:** `showDepartments()`, `viewDepartmentDoctors()`, `showFilterButtons()`, `setDepartment()`, `showDoctors()`, `bookDoctor()`<br>• **Part 4 booking:** `fillDepartmentOptions()`, `fillDoctorOptions()`, `fillTimeOptions()`, `updateCounter()`, `validateBooking()`, `handleBooking()`, `showAppointments()`, `cancelAppointment()`<br>• **Part 4 queue:** `fillTicketTypeOptions()`, `showTicketHint()`, `handleGetTicket()`, `showMyTicket()`, `showBoard()`, `showQueueFilters()`, `showQueueTable()`, `showPagination()`, `handleFilterClick()`, `handlePageClick()`, `updateQueueBadge()`, `renderQueue()`, `handleBoardClick()`, `handleCancelClick()`, `handleResetQueue()`<br>• **Part 4 FAQ and menu:** `showFaqs()`, `toggleFaq()`, `toggleMenu()` | • Named functions run each part of the page<br>• `getDateFromToday(days = 0)` and `createCounter(start = 0)` use default parameters<br>• `createCounter()` is a closure: it remembers its own count<br>• `formatDate` and `formatMinutes` are arrow functions<br>• `handle...()` functions run when the user clicks or submits |
| 4. Factory Pattern | • **Part 2:** `TicketFactory.createTicket()`, `restore()`, `getTypes()` | • `createTicket()` builds every queue ticket from its type<br>• Each ticket gets a code like `P-004`, its window, a reminder and its methods<br>• `restore()` rebuilds saved tickets after a page reload<br>• `getTypes()` lists the ticket types for the dropdown and the board |
| 5. JavaScript Basics (Variables) | • **Part 1 `const`:** `hospitalName`, `rowsPerPage`<br>• **Part 1 `let`:** `selectedDepartment`, `selectedSort`, `myTicketId`, `queueFilter`, `queuePage`, `appointments` | • `const` holds values that never change<br>• `let` holds values that change while using the page, like the selected filter and current table page |
| 6. Singleton Pattern | • **Part 3:** `QueueManager.getInstance()`<br>• **Part 4:** `const queue = QueueManager.getInstance()` | • Creates one shared queue in a private scope<br>• Always returns that same object<br>• Giving out numbers, calling the next patient and saving all go through it<br>• So two parts of the page can never hand out the same number |
