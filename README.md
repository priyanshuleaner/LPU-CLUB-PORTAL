LPU Club Volunteer Portal

A responsive front-end web application prototype designed to streamline student club volunteer registrations, application reviews, and role allocations at Lovely Professional University (LPU).

  Academic Project Prototype · Student Project (G1)
  Note: This is a front-end demonstration built for academic purposes using browser   localStorage. It is not connected to an official live LPU server or database.

Overview
The LPU Club Volunteer Portal provides a clean, single-page interface for both student applicants and club coordinators. Students can submit volunteer applications for campus clubs and specific event roles, while coordinators can track summary statistics, filter applicants in real time, copy contact details with one click, and update selection statuses.

Key Features
1. Live Summary Dashboard
Automatically calculates and updates key metrics in real time:
Total Volunteers
Pending Review
Selected
Available Clubs

2. Volunteer Registration & Validation
Collects Student Name, Registration Number, Course & Semester, Contact Info (WhatsApp / LPU Email), Preferred Club, Preferred Role, and Statement of Interest.
Duplicate Prevention: Automatically checks existing records to prevent the same registration number from submitting multiple applications to the same club.
Input Sanitization: Escapes user-submitted text before rendering to prevent Cross-Site Scripting (XSS).

3. Application Management & Actions
Status Controls: Coordinators can mark applications as Selected, Rejected, or Delete entries directly from the table.
Quick Contact Copy: Includes a one-click Copy button next to each applicant's phone number or email address for fast outreach.

4. Real-Time Search & Multi-Criteria Filtering
Instant Search: Filter records dynamically by student name, registration number, course/semester, or contact info.
Dropdown Filters: Narrow down applications simultaneously by Club, Role, and Application Status (Pending, Selected, Rejected).

5. Persistent Demo Storage
Uses the browser's localStorage API (lpu_club_volunteers_v2) so changes persist across page reloads.
Comes preloaded with sample LPU student records and includes a Reset demo data button to restore the default dataset anytime.

6. Responsive Design
Built with CSS Grid and Flexbox, adapting seamlessly across desktop monitors, tablets, and mobile screens.
Available Clubs & Roles
Available Clubs
Volunteer Roles
Coding Club
Event Management
Dance Club
Technical
Music Club
Design / Media
Sports Club
Anchoring
Photography Club
Logistics
Drama Club

Project Structure

lpu-club-volunteer-portal/
├── index.html      # Main HTML layout, registration form, stats cards, and records table
├── STYLE.css       # Custom styling, LPU-inspired color palette, badges, and responsive breakpoints
├── script.js       # Application logic, localStorage handling, filtering, and DOM updates
└── README.md       # Project documentation


Getting Started
No build tools, package managers, or backend servers are required to run this project.
Download or Clone the project folder so that index.html, STYLE.css, and script.js are in the same directory.

Open the App:
Double-click index.html to open it directly in any modern web browser (Chrome, Edge, Firefox, Safari), or
Open the folder in VS Code and launch it using the Live Server extension.

Technologies Used

HTML5 — Semantic markup and accessible form/table structure (aria-live, aria-label).

CSS3 — CSS Custom Properties (variables), CSS Grid, Flexbox, and responsive media queries.

JavaScript (ES6+) — DOM manipulation, event delegation, Clipboard API, and Web Storage API (localStorage).
