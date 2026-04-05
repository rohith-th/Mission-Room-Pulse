About

Mission Room Pulse is a personal productivity app built specifically for Product Managers and Product Leaders. It runs entirely in your browser from a single HTML file — no server, no installation, no account, no subscription.
Everything you need to run your week is in one place: a smart morning briefing, task board, initiative roadmap, QBR tracker, journal, key dates calendar, and sticky notes.

Your data stays on your machine. Always.
This app is built on a local-first principle. Your data never touches a server.

When you connect a folder on your computer, the app writes your data as plain JSON files directly to that folder:

Features at a glance
Smart Briefing — surfaces urgent tasks, upcoming key dates, QBR items not raised, and roadmap go-lives at the start of every session. Clickable — jumps you directly to the relevant item.
Track — Kanban board with four columns and importance tagging (Low → Boss)
Prioritise — Eisenhower matrix for urgent vs important decisions
Roadmap — multi-roadmap canvas with drag-and-drop initiative placement by date
QBR Plan — quarterly business review tracker with raised/not-raised status
Journal — product wiki with multiple products and rich-text pages
Key Dates — calendar + list view for important events
Sticky Notes — freeform pinboard
Configure — appearance, storage, profile, backup & restore

File	What it stores
tasks.json	All your tasks — name, due date, importance, status, Eisenhower quadrant
roadmaps.json	Your product roadmaps, initiative timelines, categories, and swimlanes
qbr.json	QBR items, IPT numbers, squads, raised status, and session dates
journal.json	Product notes — organised by product and page
keyDates.json	Key calendar events — go-lives, meetings, deadlines, holidays
stickies.json	Sticky note content and colours
config.json	Your profile name, avatar, and appearance settings

These are plain, human-readable JSON files. You can open them in any text editor, back them up to any cloud drive, or version control them with git.

Browser support
Browser	Support
Chrome (v86+)	✅ Full support — all features including folder sync
Edge (v86+)	✅ Full support — all features including folder sync
Firefox	⚠️ Partial — app works, but folder sync unavailable. Data saves to browser storage only
Safari	⚠️ Partial — app works, but folder sync unavailable. Data saves to browser storage only
Mobile browsers	⚠️ Layout not optimised for mobile. Use on desktop
Folder sync (File System Access API) requires a Chromium-based browser. Without it, all data is still saved safely in localStorage — you just won't get the portable JSON files.

Add this section to your README, just before the License section:


## Disclaimer

This software is provided as-is, for personal productivity use only.

The author makes no warranties — express or implied — about the reliability, accuracy, or fitness of this app for any particular purpose. Use it at your own risk.

**Your data is your responsibility.** The app stores everything locally on your machine. The author is not liable for any data loss, corruption, or accidental deletion that may occur through use of this software, browser updates, file system changes, or any other cause.

Always keep your own backups. The built-in Download backup feature exists for this reason — use it regularly.

By using this app, you accept full responsibility for your data and any outcomes arising from its use.
