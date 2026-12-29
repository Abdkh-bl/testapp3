# JourneySpace v3

Open `index.html` in a browser or VS Code Live Server.

Demo user: `alex@example.test` / `demo123`
Demo moderator: `admin@example.test` / `admin123`

## Improvements
- New registrations always go to the mandatory selection of at least three interests.
- Search query and expanded comments persist across likes/comments and rerenders.
- Mobile navigation includes Moderation for admins.
- Whitespace-only names and text posts are rejected.
- Post dates use the user's local calendar day.
- `js/api.js` merges custom headers after other request options.
- Invitations now have sent/received lists, pending/accepted/declined states, and buttons that show Invited or Connected.
- Publishing streak appears on home and profile, counting consecutive local dates with posts (today or yesterday must have activity).
- Profile interests can be edited, maintaining a minimum of three.
- Improved keyboard focus styles.
- Audio posts, photo uploads, profile pictures, badges, comments, likes, private journeys, and admin moderation remain.

## Limits
Frontend demonstration only. Data and demo passwords are in browser localStorage; this is not real authentication. Media is limited to 1 MB per file and stored locally. No server or external music integration. The PHP/MySQL team must implement real sessions, authorization, password hashing, secure uploads, access control, transactional operations, and security tests. No real credentials or personal data should be used.

The professor requires documenting AI prompts in a `prompts` folder with model name/version (Microsoft 365 Copilot, GPT-6 reasoning model).
