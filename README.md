# Shine Login — iPhone home-screen app

The logged-in Shine app (`App-login/`) as an iPhone home-screen web app — the iPhone version of the Android APK in
`../android preview/`, built the same way as `App-logout/ios-app-git/` (the logged-out previews).

| Folder | App name | Opens |
|---|---|---|
| `login/` | Shine Login | splash → logged-in homepage (`App Dashboard/app-home-login.html`) · Jobs tab → `My Jobs/my-jobs.html` · Docket tab → `Docket/docket.html` · Me tab → `Profile/profile.html` · a job card → `JD Page/jd-page.html` (`jd.html`) |

The app opens on its splash (`splash.html`, dark midnight navy #0C1731, ≈ 2.4 s — two shooting stars meet at the logo,
then a sunrise glow rises from the bottom), which hands over to the logged-in homepage (`index.html`). The homepage
sends a fresh launch to the splash itself (once per session), so the installed icon always starts with the splash.
The Jobs tab opens My Jobs (`my-jobs.html`: Recommended · Saved · Applied, with the App-logout JSRP job cards) and the
Docket tab opens the Docket screen (`docket.html`); the Me tab opens the Profile page (`profile.html`), whose cards are the shared card components in `App-login/app-components/cards/` (resume, profile info, key skills, work & education, links — with a new Job Preferences section at the end); the skills are the shared tags atom `App-login/app-components/atoms/tags`. The tabs keep a native
history (swipe back returns to the previous tab). Menu, search, job/company/job-details pages, the check-in sheets and the
profile editors aren't built yet — those taps stay on their screen.
The bottom tab bar is the shared component `App-login/app-components/bottom-tab-bar` (v1.3.1): 104 pt tall on iPhones with a
home indicator — 12 top, 56 tab, 36 bottom (the 34 pt safe area + 2) — and 80 pt without one. Changing tab plays the
Stretch + Flip motion as the new screen opens (the grey wash stretches across, the icon turns over to filled; none with
Reduce Motion on).
Swiping back inside Docket › Expired or My Jobs › Saved › Expired returns to the list (shared sub-view helper
`App-login/app-components/sub-view`).
Every job on My Jobs and Docket is the shared job-card component (`App-login/app-components/cards/job-card`, v2.1.0, on the shared card container `cards/card-container`; the expired row is `app-components/cards/nav-card` and the Expired-page note `app-components/alert`): active cards act, Applied / Action Taken cards only show what you did and when, expired cards are grey and open from the expired nudge.
Tapping a job card opens the job (`jd.html`, the JD page): on My Jobs any card but an expired one, on Docket a matched
job and an Action Taken card — anywhere on the card — and a recruiter's invite through its **Job details** link.
Swiping back returns to the same tab and scroll; a save or an application made on the JD page shows on the list.
Every icon in the pages is a file from the app's icon set (`App-login/app-components/atoms/icons`, v2.0.0 — the design
team's App Icon files, named `ic_{name}-{outline|solid}`, coloured in code).
The top bar is the shared top-app-bar component `App-login/app-components/top-app-bar` (v3.0.0 — its menu, back, Search Jobs and status are the buttons atom `app-components/atoms/buttons`, v1.3.0): Home's floating brand
bar and the title bar on My Jobs / Docket share one frame, so the menu (part of the top app bar since v2.3.0, always first), the logo /
title and the right edge sit on the same spot on every tab. Titles are 20 / 24 bold. On iPhone the title bar is the standard 44 pt bar right under the status bar, nothing in the header moves
while a list scrolls, and the bar keeps the page colour so it always matches the status bar; a hairline marks the scroll edge (the menu itself isn't built yet).
The Searches / Actions switcher on Home and the Docket / My Jobs tabs are the shared segment-control component
`App-login/app-components/segment-control` (one 40 px control everywhere; v1.1 stretch switch motion —
the thumb stretches to the tapped option, none with Reduce Motion on).
Docket's and My Jobs' "Remove this saved job?" confirmation is the shared bottom-sheet component `App-login/app-components/bottom-sheet`
(inline buttons; on iPhones with a home indicator they sit 16 pt above the 34 pt safe area).

**Launch screen:** iPhone shows a launch screen before a home-screen app has loaded. The app ships plain #0C1731 launch
images (`icons/launch-*.png`, one exact size per iPhone screen, linked as `apple-touch-startup-image`), the same colour
as the splash's first frame, so tapping the icon shows only the Shine splash.

`login/` is a self-contained app: pages, fonts, a web-app manifest, home-screen icons (the same icon as the logged-out apps in `App-logout/ios-app-git`: the splash background — midnight navy with its sunrise — and the white Shine logo at 85% of its old width; an icon already on a Home Screen only changes after it is removed and added again)
and an offline cache (`sw.js`). `index.html` at the root is the install page.

## Publish (GitHub Pages)
This folder is its own git repo (branch `main`, no commits yet).
1. On GitHub create an empty repo named `ios-preview`.
2. From this folder: `git add -A`, `git commit -m "Shine Login iPhone preview"`,
   `git remote add origin https://github.com/Rmallick89/ios-preview.git`, `git push -u origin main`
   (the password is a personal access token).
3. On GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root → Save**.
4. After a minute the install page is at `https://rmallick89.github.io/ios-preview/`.

## Install on an iPhone
Open the install page in **Safari** → tap **Shine Login** → **Share → Add to Home Screen → Add**. Open it once while
online; after that it also works offline. It sits next to the logged-out previews (Shine Preview / Folder / Cards).

## Updating
The pages are copied from the Android APK so both platforms show the same build. After App-login changes and
`../android preview/app-login.apk` is rebuilt, run `python3 build_ios.py "../android preview" .` here (it refreshes `login/`
and the offline cache version, keeping the icons), then commit and push. The installed app picks up the new version the
next time it's opened online. If the launch colour changes, delete `login/icons/launch-*.png` first (the script only
creates missing ones), then delete the home-screen icon and add it again (iOS saves the launch screen when the app is added).

**2026-12-09 · hamburger menu + in-app web view (v2.29 content):** the ☰ opens the hamburger menu; Jobseeker Services and
Courses open learning.shine.com inside the app (the web-view component — ← · title · ⋮, a thin loading line under the bar).
Built from the pages the same way as above; the Android APK is rebuilt to v2.29 too.

**2026-12-13 · Job Alerts (v2.67 content):** ☰ › Job Alerts opens `job-alerts.html` — alert cards (name · added date · ⋯
View details / Edit / Delete · "N new jobs found" · View jobs), create up to 5, several keywords and cities per alert.

**2026-12-16 · Profile (v2.75 content):** the Me tab's Profile page (`profile.html` v1.52) — Your Resume keeps up to 3
resumes (one card, ⋮ Make default / View / Delete, Expand), the Profile Strength widget of `profile widget (exp)/profile-C1-S1B.html`
(87 · Verify now → Add photo → Add link → Add details → all set), the editors as the onboarding, and 36-pt icon buttons on the
section heads. Only `profile.html` and the offline cache (`sw.js`) changed.

**2026-12-17 · Profile (v2.76 content):** Job search status › Actively Looking asks the last working day as Day · Month &
year (as the Notice period sheet), every notice-period chip is Small, and the resume line reads “Default • 2 MB • date”.
Only `profile.html` and `sw.js` changed.

**2026-12-17 · Docket (v2.77 content):** the Docket's cards and day header as the web Docket's mobile view — invites show the
company, its logo, the Required skills and one Apply →; matched jobs “Role That Matches Your Profile” with Save · Apply →; the
header “Today · Thu, 17 Dec”. Only `docket.html` and `sw.js` changed.

**2026-12-17 · scrolling (v2.78 content):** My Jobs and Docket scroll again — the haptics switch (the tap's tick) is no
longer put over tappable cards, which iOS treated as a drag on the switch (haptics v1.3.0, every page). A card tap still
opens the job, without a tick; its buttons still tick.

**2026-12-17 · status bar (v2.79 content):** with a sheet over a sheet (a list over a full-height editor) the status bar now
matches the dark backdrop at the top of the screen instead of a dimmed white (bottom sheet js v3.4.4).

Limits on iPhone: no tap vibration (iOS doesn't allow it for web apps); the status bar is the standard light bar.
