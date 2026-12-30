<p align="center"><img src="assets/banner.png" alt="Music City Weekend Co. showcase banner: text orders turned into routed, photographed jobs" width="100%"></p>

<h3 align="center">Text orders turned into routed, photographed jobs for a delivery crew.</h3>

Workflow automation and order management software for a delivery crew: Paddock20 turned text orders into routed, photographed jobs for Music City Weekend Co.

<p align="center"><img src="assets/badges/nextjs.svg" alt="Next.js" height="32"> <img src="assets/badges/react.svg" alt="React" height="32"> <img src="assets/badges/typescript.svg" alt="TypeScript" height="32"> <img src="assets/badges/postgres.svg" alt="Postgres" height="32"> <img src="assets/badges/better-auth.svg" alt="Better Auth" height="32"> <img src="assets/badges/maplibre.svg" alt="MapLibre" height="32"></p>

<h3><img src="assets/head-before-now.png" alt="Before and now" width="100%"></h3>

<table>
<tr>
<td width="50%" valign="top"><b>Before</b><br><br>Orders came by text, then email, and on the road that meant jumping between tools to find a detail or a photo. One order that never got texted over meant a second trip to restock a fridge.</td>
<td width="50%" valign="top"><b>Now</b><br><br>The crew logs in and checks everything in front of them. The app keeps the record and answers the common questions, and a text is for when there is a problem.</td>
</tr>
</table>

<h3><img src="assets/head-features.png" alt="Feature rundown" width="100%"></h3>

25 features, grouped by what they do.

<p align="center"><img src="assets/features.png" alt="The features, grouped by group name" width="100%"></p>

#### Take the order

<table>
<tr><td width="30%" valign="top"><b>Order Intake From Text</b></td><td valign="top">A pasted, shared, emailed or spoken order is read into stops, items and door notes.</td></tr>
<tr><td width="30%" valign="top"><b>Address Check</b></td><td valign="top">Addresses are checked before saving, with a postal check and a fallback lookup.</td></tr>
<tr><td width="30%" valign="top"><b>Email Order Intake</b></td><td valign="top">Order mail comes in and goes out through connected email.</td></tr>
<tr><td width="30%" valign="top"><b>Store Order Entry</b></td><td valign="top">A store order is checked against its stated item count before it is saved.</td></tr>
</table>

#### Dispatch

<table>
<tr><td width="30%" valign="top"><b>Dispatch and Alerts</b></td><td valign="top">An order is assigned and the person gets an alert on their phone.</td></tr>
<tr><td width="30%" valign="top"><b>Day Planner</b></td><td valign="top">The day is planned with weather and drive times.</td></tr>
<tr><td width="30%" valign="top"><b>Live Route</b></td><td valign="top">A route colored by traffic right now, with stops in order and road work flagged.</td></tr>
<tr><td width="30%" valign="top"><b>Team Map</b></td><td valign="top">The crew opts in each day, so the owner sees who is where.</td></tr>
<tr><td width="30%" valign="top"><b>Property Records</b></td><td valign="top">Each property keeps its door notes, parking and notes from past visits.</td></tr>
</table>

#### On site

<table>
<tr><td width="30%" valign="top"><b>Shopping Checklist</b></td><td valign="top">The list starts checked, the crew unchecks what is missing, and the owner sees what was left out.</td></tr>
<tr><td width="30%" valign="top"><b>Setup Photos</b></td><td valign="top">Photos are taken inside the visit, with a checklist for fridge, freezer, counter and ice bucket.</td></tr>
<tr><td width="30%" valign="top"><b>Receipts</b></td><td valign="top">Receipts are photographed during the visit and counted on the order.</td></tr>
<tr><td width="30%" valign="top"><b>Offline Mode</b></td><td valign="top">Taps and photos queue on the phone and send when the signal returns.</td></tr>
<tr><td width="30%" valign="top"><b>Progressive Web App</b></td><td valign="top">The app installs on the home screen like any other app.</td></tr>
</table>

#### Owner

<table>
<tr><td width="30%" valign="top"><b>Owner Desk</b></td><td valign="top">The owner opens a finished order to see photos, checklist and receipt count, then marks it Looks good or Redo.</td></tr>
<tr><td width="30%" valign="top"><b>Completion Email</b></td><td valign="top">An email with photos, receipts and a PDF goes out when the order is done.</td></tr>
<tr><td width="30%" valign="top"><b>Hours and Pay</b></td><td valign="top">Hours are logged on the job, and each person sees only their own pay.</td></tr>
<tr><td width="30%" valign="top"><b>Rentals Inventory</b></td><td valign="top">Rental items and stock are tracked in the app.</td></tr>
<tr><td width="30%" valign="top"><b>Monthly Report</b></td><td valign="top">A monthly report for the owner, with a PDF.</td></tr>
</table>

#### Protect and support

<table>
<tr><td width="30%" valign="top"><b>Invite Only Access</b></td><td valign="top">No public sign-up.</td></tr>
<tr><td width="30%" valign="top"><b>Passkey Sign-In</b></td><td valign="top">Face ID passkeys, Google sign-in or a QR code.</td></tr>
<tr><td width="30%" valign="top"><b>Row Level Security</b></td><td valign="top">The database keeps each business&#x27;s records apart.</td></tr>
<tr><td width="30%" valign="top"><b>Location Privacy</b></td><td valign="top">Location is shared only if turned on that day, and old points are purged.</td></tr>
<tr><td width="30%" valign="top"><b>Help Guide</b></td><td valign="top">A searchable help page written for the crew.</td></tr>
<tr><td width="30%" valign="top"><b>Scheduled Jobs and Uptime Check</b></td><td valign="top">Scheduled jobs send reminders and mail, and an outside check watches uptime.</td></tr>
</table>

<h3><img src="assets/head-built.png" alt="How it is built" width="100%"></h3>

<p align="center"><img src="assets/built.png" alt="How it is built: counts, how one record moves through the system, and the logic behind it" width="100%"></p>

A page is a screen you can open, an API route is one job the app does behind it, and a database table is one kind of record it keeps.

<h3><img src="assets/head-screens.png" alt="Screens" width="100%"></h3>

<p align="center"><img src="assets/screen-1.png" alt="After photos and the owner&#x27;s check. The crew photographs the setup, and the owner opens the order and chooses Looks good or Redo." width="100%"></p>

<p align="center"><img src="assets/screen-2.png" alt="Sign-in and the crew&#x27;s day. The orders app front door, then three crew screens: add orders from a text, check the bag at the store and hours." width="100%"></p>

<p align="center"><img src="assets/screen-3.png" alt="Paste, add and check. Paste the day&#x27;s text, add the store order and check the bag at the store." width="100%"></p>

<h3><img src="assets/head-built-with.png" alt="Built with" width="100%"></h3>

**Built with:** `Next.js` · `React` · `TypeScript` · `Postgres` · `Better Auth` · `MapLibre` · `Offline queue` · `Email notifications` · `Progressive web app`

<p align="center"><img src="assets/built-with.png" alt="Built with: Next.js, React, TypeScript, Postgres, Better Auth, MapLibre, Offline queue, Email notifications, Progressive web app" width="100%"></p>

Want something like this built? Book a Fit Call for $249 at [paddock20.com/discovery](https://paddock20.com/discovery), or email [hello@paddock20.com](mailto:hello@paddock20.com). See [website development services](https://paddock20.com/website-development).

---

<p align="center"><sub>Screens show sample data. Built by <a href="https://paddock20.com">Paddock20</a>.</sub></p>
