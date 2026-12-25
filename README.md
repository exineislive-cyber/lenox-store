# LENOX STORE

## Supabase
1. Create a project at supabase.com.
2. SQL Editor: run `supabase/schema.sql` once.
3. Authentication: turn off new user sign-ups. Add your admin user (email + strong password).
4. SQL Editor: `insert into admins select id from auth.users where email = 'you@example.com';`

## Run locally (Node 20+)
1. `cp .env.example .env.local`, then fill in the project URL and anon (publishable) key. Never use the service_role key.
2. `npm install && npm run dev`
3. Store: http://localhost:3000. Admin: http://localhost:3000/admin

## Deploy (Vercel)
1. Push to GitHub and import the repo in Vercel.
2. Add both environment variables, then deploy.
3. Commit the generated `package-lock.json` so versions stay fixed.

## Notes
- Security is enforced by Row Level Security, not by hiding /admin.
- Maintenance mode hides the storefront UI only; enabled products remain readable through the API.
