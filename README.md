Mansoura Airport

A modern airport website built with plain HTML, CSS and JavaScript (ES modules) and Supabase (PostgreSQL + Auth) as the backend. No build step, so it deploys straight to GitHub Pages.

Mansoura Airport (MNS) is a fictional airport used for this demo project.

Features

Passengers

Live departures and arrivals board
Flight search by origin, destination, date and status
Interactive seat map (First / Business / Economy) with real-time availability
Online booking (passenger, ticket, baggage and payment created in one atomic transaction)
Look up and cancel a booking with passport number + email

Staff portal (, requires a Supabase Auth login)admin.html

Dashboard statistics (flights, bookings, passengers, staff, revenue)
Create flights, update status, delete flights
View recent bookings and staff records
Project structure
mansoura-airport/
├── index.html              Home: search + live board
├── flights.html            Flight schedule and filters
├── booking.html            Seat selection and checkout
├── my-bookings.html        Find / cancel a booking
├── admin.html              Staff portal
├── css/
│   ├── base.css            Design tokens, reset, typography
│   ├── layout.css          Header, footer, hero, grids
│   └── components.css      Buttons, forms, cards, tables, seat map...
├── js/
│   ├── config.js           <-- put your Supabase URL + anon key here
│   ├── constants.js        Cabin rules, statuses
│   ├── supabaseClient.js   Supabase client
│   ├── utils.js            Formatting + helpers
│   ├── api/                All Supabase calls (flights, bookings, admin)
│   ├── components/         Layout, UI helpers, flight renderers
│   └── pages/              One script per page
└── supabase/
    ├── schema.sql          Tables, view, RLS policies, RPC functions
    └── seed.sql            Demo data
Setup
1. Create the database
Create a project at supabase.com.
Open SQL Editor, paste and run .supabase/schema.sql
Run to load airports, airlines, flights, staff and sample bookings.supabase/seed.sql
2. Connect the website

Open and paste your values from Project Settings > API:js/config.js

js
export const SUPABASE_URL = 'https://xxxxxxxx.supabase.co';  export const SUPABASE_ANON_KEY = 'eyJ...';  the "anon public" key

The anon key is meant to be public. Data is protected by Row Level Security. Never commit the key.service_role

3. Create a staff (admin) account
Supabase Dashboard > Authentication > Users > Add user (email + password).
In the SQL Editor, grant that user admin access:
sql
insert into public.admin_users (user_id)
select id from auth.users where email = 'your-email@example.com';
4. Run locally

ES modules need a web server (opening the file directly will not work):

bash
python3 -m http.server 8000
# open http://localhost:8000
5. Deploy on GitHub Pages
bash
git init
git add .
git commit -m "Mansoura Airport website"
git branch -M main
git remote add origin https://github.com/<your-user>/mansoura-airport.git
git push -u origin main

Then on GitHub: Settings > Pages > Build and deployment > Deploy from a branch > main / (root).

If you use Supabase Auth for the staff portal, add your GitHub Pages URL under Authentication > URL Configuration > Site URL.

Database design (15 tables)

airports, , , , , , , , , , , , , , (+ for staff logins).terminalsgatesairlinesaircraft_modelsaircraftroutesflightspassengersbookingsticketsbaggagepaymentsemployeescrew_assignmentsadmin_users

Relationship	Type
Airport - Terminal - Gate	one-to-many
Airline - Aircraft, Aircraft_Model - Aircraft	one-to-many
Airport - Route (origin and destination)	one-to-many (twice)
Route / Aircraft / Gate - Flight	one-to-many
Passenger - Booking - Ticket - Baggage	one-to-many chain
Booking - Payment	one-to-many
Flight - Employee (via crew_assignments)	many-to-many
Security model
Public (anon) can only read airports, terminals, gates, airlines, aircraft, routes and flights.
Passenger, booking, ticket, payment and staff tables are not readable by the public.
Passengers create, look up and cancel bookings only through functions (, , ). Prices and cabin class are calculated on the server, and a unique index prevents double-booking a seat.SECURITY DEFINERcreate_bookinglookup_bookingscancel_booking
Admin access requires a Supabase Auth login whose user id exists in .admin_users
Tech stack

HTML5 · CSS3 (custom properties, grid) · JavaScript ES modules · Supabase (PostgreSQL, Auth, RLS, RPC) · GitHub Pages
