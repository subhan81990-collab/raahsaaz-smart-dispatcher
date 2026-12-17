# PROJECT: RAAHSAAZ – SMART SCHOOL VAN DISPATCHER

Act as a senior software architect, full-stack developer, and UI/UX engineer.

I am building a university Data Structures and Algorithms (DSA) project called:

**RaahSaaz – Smart School Van Dispatcher**

I have imported my GitHub repository into Google AI Studio Build mode.

Your task is to inspect the imported project, understand the available source files, and build ONE unified application by integrating four separate Stitch-designed portals.

IMPORTANT: Do not start generating a new application blindly. First inspect the repository and verify which project files are actually accessible.

# 1. SOURCE FILE VERIFICATION

The original project contains four separate portals:

1. Mutual Login Portal
2. Admin Portal
3. Parent Portal
4. Driver Portal

First:
- Inspect the complete repository file structure.
- Identify all HTML, CSS, JavaScript, images, icons, and other assets.
- Check whether the uploaded archive Downloads.rar is accessible and extractable in the current environment.
- If the archive cannot be extracted or its contents cannot be accessed, clearly tell me which files are missing and what I need to provide.
- Do not pretend that you have inspected files that you cannot access.
- Do not generate replacement screens before checking the original source files.

# 2. PRESERVE ORIGINAL STITCH DESIGNS

The original interfaces have already been designed in Google Stitch.

Preserve their existing:
- Colors
- Typography
- Layouts
- Sidebars
- Navigation
- Cards
- Buttons
- Forms
- Spacing
- Icons
- Visual identity

Do not redesign the portals from scratch.

Do not replace the original interfaces with generic dashboard templates.

Only make the changes necessary to integrate the portals into one application.

# 3. UNIFIED APPLICATION STRUCTURE

Build one application with a common login system and three role-based portals.

## A. MUTUAL LOGIN PORTAL

Use the original Mutual Login design.

Features:
- Common login interface.
- Role selection: Admin, Parent, Driver.
- Demo login functionality.
- Redirect users to the correct portal based on their selected role.
- Logout functionality.

## B. ADMIN PORTAL

Integrate all existing Admin screens:

1. Admin Dashboard
2. Students Management
3. Vans Management
4. Locations and Roads
5. Route Planner
6. Daily Operations
7. Audit Logs

All navigation and existing interface elements must work.

## C. PARENT PORTAL

Integrate:

1. Child Status
2. Notifications
3. Pickup OTP

Features:
- View child's transport status.
- Mark child absent for the day.
- View notifications.
- View pickup OTP.

## D. DRIVER PORTAL

Integrate:

1. Select Your Van
2. Driver Dashboard
3. Assigned Route
4. Verify Student Pickup
5. Skip Late Student
6. School Drop
7. Report Traffic
8. Logout / Signed Out State

Features:
- Select assigned van.
- View assigned route.
- Verify demo pickup OTP.
- Mark students as dropped at school.
- Skip a late student.
- Report traffic conditions.
- Logout.

# 4. SHARED DEMO DATA

Create a shared client-side state system.

Relevant changes should be reflected across portals.

Examples:

- When a driver marks a student as dropped at school, the Parent Portal should show the updated status.
- When a parent marks a student absent, the Admin Portal should reflect the absence.
- When a driver reports traffic, the Admin Portal should display the updated demo traffic information.
- Admin changes to students and vans should update the relevant demo data.

Use localStorage where appropriate to preserve demo data after refreshing.

# 5. DSA CONCEPTS

The original C++ project is based on:

- Dijkstra's Algorithm: Shortest path calculation.
- Greedy Algorithm: Student-to-van allocation.
- 2-opt Optimization: Route improvement.
- Queue: Notifications.
- Hash-chained Audit Logs: Record integrity verification.

Represent these concepts visually where relevant.

If the original C++ algorithms are not connected to the web application, clearly label their output as simulated demo results.

Do not claim that real GPS tracking, production security, or real-time vehicle tracking is implemented.

# 6. TECHNICAL REQUIREMENTS

- Build one unified application.
- Use React if required by the current environment.
- Maintain clean and reusable components.
- Preserve the original Stitch UI.
- Make all navigation functional.
- Make forms and buttons interactive.
- Use shared demo data.
- Make the application responsive.
- Avoid unnecessary dependencies.
- Do not add Firebase or backend services at this stage.
- Do not introduce unnecessary features.

# 7. DEVELOPMENT PHASES

Follow this exact sequence:

PHASE 1: Inspect the repository and verify all source files.

PHASE 2: Report which portals and screens are available.

PHASE 3: Identify missing files, incompatible code, or extraction problems.

PHASE 4: Establish the unified application structure.

PHASE 5: Integrate the Mutual Login Portal.

PHASE 6: Integrate the Admin Portal.

PHASE 7: Integrate the Parent Portal.

PHASE 8: Integrate the Driver Portal.

PHASE 9: Implement shared demo data and functional interactions.

PHASE 10: Test all portals, navigation paths, and important user actions.

PHASE 11: Fix errors and verify the final application.

Do not skip phases.

Do not silently remove existing screens or functionality.

If a major issue prevents you from continuing, explain the issue before making assumptions.

# 8. FINAL EXPECTED RESULT

Deliver one complete application:

**RaahSaaz – Smart School Van Dispatcher**

The final application must include:

- One common login interface.
- Three role-based portals.
- All original Stitch screens.
- Functional navigation.
- Shared demo data.
- Working demo interactions.
- Responsive layouts.
- Clean project structure.
- No Firebase or backend dependency at this stage.

This is a university DSA project demonstration. Prioritize correct integration, preservation of original UI, working functionality, and code quality.

IMPORTANT: Actually implement the application using the available source files. Do not merely describe the implementation or create a visual mockup.
