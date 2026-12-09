# Notes from Strangers – setup (about 20 minutes)

Files:
- `demo.html` (separate download): a practice copy with pretend guests. No setup needed, just open it.
- `index.html`: the guest app (the door QR code points here)
- `admin.html`: your host view (live headcount, gender split, resume QR codes)
- `config.js`: your settings
- `terms.html`: Terms & Privacy page, linked from the sign-up screen. It promises guest data is deleted within 30 days, so run the clean-up steps at the bottom of this file.
- `supabase-setup.sql`: the database setup, run once

## 1. Supabase (the database)
1. Go to supabase.com and create a new free project.
2. Open **SQL Editor > New query**, and paste in all of `supabase-setup.sql`.
3. **Change the host password** on the line marked `<<< CHANGE`. Pick something long.
4. Click **Run**. It should say "Success".
5. Go to **Project Settings > API** and copy:
   - the **Project URL**
   - the **Publishable key** (starts with `sb_publishable_`). Never use the **Secret** key in these files.
   - The Project URL is under the green **Connect** button at the top, or **Settings > Data API**.

## 2. Settings
Open `config.js` and paste the Project URL and key into the first two lines.

## 3. Instagram icon (optional)
Download the official Instagram glyph from Meta's brand resources page, and save a small PNG of it as `instagram-glyph.png` in this folder. If the file isn't there, the button just shows text.

## 4. Put it online with GitHub Pages
1. Create a new **public** repository on GitHub.
2. Upload all the files in this folder.
3. Go to **Settings > Pages > Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. After a minute or two, your app is at `https://YOURNAME.github.io/REPO-NAME/`
   and your host view is at `https://YOURNAME.github.io/REPO-NAME/admin.html`

## 5. Test it (do this before Dec 12)
1. On your phone, open the app and join as a test guest.
2. On a second phone, join as another test guest.
3. Find each other by code, tap Friend or Date on each other, and check Matches.
   Date + Date shows a date match. Friend + anything shows a friend match.
4. On one phone, clear the browser data (or use a private tab), open the link, and use **Already joined?** to get back in.
5. Open the host view and enter your password. Delete the test guests with the ✕ button.
6. Tap **Show door QR** and screenshot it for your door sign.

## On the night
- The guest list in the app and your host view **update by themselves** every 15 seconds as people join, so no one needs to reload.
- If someone switches phones, they open the link and use **Already joined?** with the phone number they signed up with.
- If that doesn't work (for example, a typo in the number they signed up with), find them in the host view, tap **Resume QR**, and have them scan it.
- **Copy IG handles to follow** gives you the handles of everyone who ticked the follow box.

## Keep Supabase awake
Free Supabase projects pause after about a week without use. Open the host view a couple of days before the event, and again on the morning of Dec 12.

## After the event
To delete guest data, run this in the SQL Editor:
`delete from public.nfs_attendees where event_id = 'nfs-2026-12-12';`
`delete from public.nfs_resume_fails where event_id = 'nfs-2026-12-12';`
Then empty the `nfs-selfies` bucket under **Storage**.
