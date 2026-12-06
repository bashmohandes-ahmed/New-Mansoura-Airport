Mansoura Airport Management System
A React + Vite airport management dashboard with a Supabase (PostgreSQL) backend. The interface is written in English and the source code is separated into reusable components, pages, styles and database files.
Features
- Dashboard with flight schedule, operational indicators and CSV export.
- Database management screens for airports, terminals, gates, airlines, aircraft models, aircraft, routes, flights, passengers, bookings, tickets, baggage, payments, employees and crew assignments.
- Create, edit, delete, refresh and search records after Supabase is configured and a user signs in.
- Supabase email/password authentication.
- PostgreSQL foreign keys, unique constraints, validation checks, indexes, timestamps and Row Level Security policies.
- Responsive desktop and mobile layout.
- Preview records are fictional and are displayed only when live database access is not active. The SQL script does not insert fabricated airport or flight data.
1. Create the Supabase project
1. Create a project at Supabase.
2. Open SQL Editor in your project.
3. Open supabase/schema.sql from this repository, copy its full contents and run it.
4. Open Project Settings → API (or the project's API keys page) and copy the Project URL and publishable/anon key.
The schema creates these tables:

airports, terminals, gates, airlines, aircraft_models, aircraft, routes, flights, passengers, bookings, tickets, baggage_items, payments, employees, and flight_crew.
2. Configure the frontend
From the project root, copy .env.example to a new file named .env and replace the placeholders:
VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY
Do not commit .env to GitHub. It is excluded by .gitignore.
3. Create a login user
In Supabase, open Authentication → Users → Add user and create the email/password account that will be used to sign in to this dashboard. Disable public sign-ups in Supabase Auth unless your project specifically needs them.

The SQL script enables Row Level Security and allows authenticated users to manage records. Therefore, create accounts only for people who should have access to the airport database.
4. Run locally
Install Node.js (LTS), then run:
npm install
npm run dev
Open the local URL printed by Vite, usually http://localhost:5173.

To verify a production build:
npm run build
npm run preview
5. Publish to GitHub and Vercel
1. Create a new empty GitHub repository.
2. Upload the project files or use Git:
git init
git add .
git commit -m "Initial Mansoura Airport Management System"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
3. In Vercel, import the GitHub repository.
4. Add VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY under the Vercel project's Environment Variables.
5. Deploy. Re-deploy after changing environment variables.
Vercel detects Vite automatically. Build command: npm run build. Output directory: dist.
Suggested data-entry order
Because the schema enforces foreign-key relationships, add records in this order:
1. Airports → Terminals → Gates.
2. Airlines → Aircraft Models → Aircraft.
3. Routes → Flights.
4. Passengers → Bookings → Tickets.
5. Baggage Items and Payments.
6. Employees → Crew Assignments.
Important security notes
- The frontend uses only the Supabase URL and publishable/anon key. Never put the service_role key, database password or other secret credentials in frontend code or GitHub.
- RLS policies restrict database access to authenticated Supabase users. The included policy grants CRUD access to authenticated users, so only create accounts for trusted staff. For a production deployment with multiple permission levels, add role-based policies before inviting broader groups.
- This is a management-system starter project, not an airline reservation/payment gateway. Payment rows are record-keeping entries; no card details or payment processing are implemented.
- Preview data is illustrative only. Replace it with authorized airport data after connecting Supabase.
