---
name: librecam-job-dashboard
description: "Build a private office dashboard of active jobs with their newest LibreCam photos, who took them and when, using the LibreCam API on Pro. Use when someone wants a job board, photo dashboard or a way to spot jobs that have gone quiet."
---

# Playbook: build a job dashboard with live photos

> A playbook for Claude Code or Codex: one screen with every active job and its newest photos, who took them and when. Data, build order, rules and checks.

One screen for the office: every active job, its newest photos, who took them and when. You build the screen. LibreCam handles everything up to it.

## Result

A private web page listing your active jobs, the ones with new photos first. Each job shows its latest photos with the person's name and the time, and flags jobs that have gone quiet.

## Who does what?

| Part | Who handles it |
| --- | --- |
| Taking photos, with or without signal | LibreCam |
| Uploading, sorting by job and storing | LibreCam |
| Who took each photo, when and where | LibreCam |
| Weather for a photo and storm history for a job | LibreCam (in Pro) |
| Which jobs are active, and your job numbers | Your system |
| The page, its sign-in and a small server | You build it |

## What you need

• LibreCam Pro, for the API. An owner or admin opens API in the LibreCam web app to make a key and get the details your coding agent needs. See [pricing](https://librecam.com/pricing).
• A place to run a small web app with a server side. The key stays there.
• Your list of active jobs, even if it's a spreadsheet

## Settle first

• Who can open the page, and how do they sign in?
• What makes a job active, and where is that recorded?
• Is there a job number that can match your jobs to LibreCam projects?
• How fresh does it need to be? Every few minutes suits most offices.
• After how many workdays without a photo is a job quiet?
• Do you want weather on the photos and storm history on the jobs?

## Data to keep

| Field | Why |
| --- | --- |
| Your job number | Matches your job to the LibreCam project. The API can store it on the project too. |
| LibreCam project ID | The key for everything else. Names and addresses change. |
| Job status | Keeps finished jobs off the page |
| ID, time and photographer of the newest photos | Sorts the page and finds quiet jobs |
| When the job was last checked | Shows how fresh the page is |

## Build order

### 1. Read one project

From the server, fetch one real project over the API (in Pro) and print its newest photos with names and times. Stop here until it matches the app.

### 2. Match the jobs

Link each active job to a LibreCam project by job number, then address. List the ones that don't match for a person to settle.

### 3. Refresh on a schedule

Check active jobs one after another, every few minutes or as often as the office needs.

### 4. Build the page

Jobs with new photos first. Show the small version of each photo and open the full one on a tap.

### 5. Add webhooks

Set one up in the LibreCam web app, so your server hears about a new photo and checks that job right away. Keep the schedule running too, so the page catches up if your server was down.

### 6. Add weather and storm history

When a webhook reports a new photo, get the weather for that photo and the storm history for that job, and show them beside the photos. They can arrive a little after the photo, so check again on the next refresh.

### 7. Flag the quiet jobs

Mark active jobs with no photo in the number of workdays you settled on.

### 8. Put sign-in in front

Add it before anyone else gets the address. These are your customers' homes.

## Rules

• The API key stays on the server, in a secret store or an environment setting. It never reaches the browser, the code repository or a chat.
• Give the key only the access it needs. This page only reads.
• Save photo IDs, not photo links, and have the server ask for the links when the page loads.
• Leave the photos in LibreCam. Copying them all brings back the storage you were avoiding.
• Show the time in the job's time zone, and use when the photo was taken, not when it uploaded. The two differ when a crew has no signal.
• Check the signature on each webhook before acting on it.
• Some photos and jobs have no weather or storm history, such as a photo with no location. Leave the space empty rather than guess.
• If a refresh fails, keep the last good page and say how old it is.

## Paste this into Claude Code or Codex

“Read https://librecam.com/agents/playbooks/job-dashboard.md and build it for my company. Ask me the questions under ‘Settle first’ before you write any code. I'll give you the LibreCam API details from my account.”

## Done when

• A photo taken on a phone shows up after the next refresh, on the right job, with the right name and time
• A page left open overnight still loads its photos
• The API key appears nowhere in the browser's page source or network requests
• Someone who isn't signed in sees no job and no photo
• A photo taken offline shows the time it was taken
• A new photo with a location shows its weather, once it's ready
• With webhooks turned off, new photos still arrive on the schedule
• The list of unmatched jobs is empty, or a person has looked at each one

## What to build next

Put a “Take photos” button on each job with the [crew camera playbook](https://librecam.com/agents/playbooks/crew-camera-in-your-app), so the office can send someone straight to the shot it's missing. Then let your agent act on what it sees: when a job goes quiet, it assigns someone a checklist for the missing photos, and that person gets a push notification.

## Frequently Asked Questions

### Can I build this on Start Free?

The dashboard uses the API, which comes with Pro. On any plan, a connected assistant can answer the same questions in a chat, such as which jobs had photos today.

### How many jobs can it show?

Start with your active jobs. The server checks them in turn, so a longer list takes longer to refresh.

### Can customers see it?

Keep this page for the office. To show a customer their job, share a gallery from LibreCam, which opens in any browser.

## Put the camera in your crew's hands.

Start Free is $0, with no per-user fees.

---

- HTML version: https://librecam.com/agents/playbooks/job-dashboard
- Site guide for agents: https://librecam.com/llms.txt
