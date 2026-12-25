# Αφήγηση: setup guide

Open `site/index.html` in a browser to see the demo (sample books, silent audio).

## 1. Database and storage
1. Create a project at supabase.com (an EU region).
2. SQL Editor: paste all of `schema.sql` and press Run.

## 2. Your admin account
1. Authentication → Users → Add user (your email, a strong password, auto-confirm).
2. In the SQL Editor run:
   `insert into admins select id from auth.users where email = 'YOU@EXAMPLE.COM';`
3. In the Authentication settings, turn off new user sign-ups.

## 3. Connect the site
In `site/index.html`, find `CONFIG` and fill in:
- `url`: your Project URL
- `key`: the publishable (or anon) key. Never the secret or service_role key.
- `youtube`: your channel link
- `email`: your contact address

## 4. Put it online
1. Go to app.netlify.com/drop and drag in the `site` folder.
2. Your domain: in Netlify, open Domain management, add the domain, then copy the DNS records it shows into your domain registrar.
3. Admin panel: `https://your-domain/#admin`

To update the site later, drag the folder in again.

## Good to know
- Free Supabase: 50 MB per file, 1 GB total. Full audiobooks usually need the Pro plan (then raise the file size limit in Storage settings).
- Free projects pause after a week of inactivity.
- Files are served from public links. "Unpublish" hides a book from the site, but anyone who already has the file link can still open it.
- Publish only recordings you have the rights to. A public-domain book can still have a protected translation or recording.
- Have the privacy text checked against GDPR before launch.
