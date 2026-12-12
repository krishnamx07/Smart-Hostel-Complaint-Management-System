# Smart Hostel Complaint Management System

[Open the live portal](https://smart-hostel-complaint-management.vercel.app/)

A hostel complaint portal where students report issues, staff resolve assigned work, admins manage complaints and accounts, and wardens monitor progress. The live app is hosted on Vercel and uses PostgreSQL on Supabase.

The live deployment includes updates made after the code currently checked into this repository. This README describes the live portal. It is a project demonstration and has not been officially adopted by a hostel.

## Roles

| Role | What they can do |
| --- | --- |
| Student | Register, submit complaints, and track their own complaints |
| Staff | See assigned complaints, update their status, add resolution remarks, and escalate issues |
| Warden | View the complaint dashboard and trends |
| Admin | See all complaints, assign or reassign staff, manage users and invitations, and view reports |

Existing admins can invite a new admin or warden. The recipient opens the invitation link and sets their own password.

## Complaint workflow

1. A student submits a complaint with a category, priority, title, and description.
2. The system looks for active staff in the matching department and current shift. It considers unresolved workload and complaint priority, then assigns eligible staff with the lowest workload.
3. The assigned staff member receives a notification and can resolve or escalate the complaint.
4. The student sees the updated status in **My Complaints**. The complaint history records the action and remark.
5. Complaints in **Other**, or complaints with no eligible staff, go to an admin for manual assignment. Admins can also reassign complaints when needed.

Automatic assignment applies to Electrical, Plumbing, Food, Cleanliness, Internet, and Security. A student can submit a noise issue under **Other**, which an admin may assign to Security.

## Technology

- HTML, CSS, and vanilla JavaScript frontend
- Node.js and Express backend
- PostgreSQL database hosted on Supabase
- Vercel deployment
- Password hashing, signed session cookies, and server-side role checks

## Try it

Visit the [live portal](https://smart-hostel-complaint-management.vercel.app/) and register as a student to submit and track a complaint. Admin, warden, and staff access requires an existing account or an admin invitation. Account passwords are kept out of this public README.
