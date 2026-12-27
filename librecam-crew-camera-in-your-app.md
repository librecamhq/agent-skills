---
name: librecam-crew-camera-in-your-app
description: "Add a “Take photos” button to an app, page or QR code that opens the LibreCam camera on the right job. Use when someone is building a job, field service or work order app and needs a camera or job photos in it."
---

# Playbook: add a crew camera to your own app

> Building your own job app? One link opens the LibreCam camera on the right project, so you don't build or maintain a camera. Links, build order and checks.

Your app has the schedule, the work order or the job list. One link takes the crew from there to the LibreCam camera, on the right project. It works on every plan.

## Result

A “Take photos” button on each job in your app. The crew taps it, LibreCam opens its camera on that project, and the photos land in the right place.

## Who does what?

| Part | Who handles it |
| --- | --- |
| The camera, offline photos and uploads | LibreCam |
| Storing photos and showing them to the office | LibreCam |
| The job list, work order or schedule | Your app |
| Matching each job to its LibreCam project | Your app |

## What you need

• LibreCam on each crew member's phone, signed in. Every plan has unlimited users.
• A place to put the link: a web app, a phone app, an email, a text or a QR code
• The LibreCam project ID for each job. A [connected agent](https://librecam.com/agents/playbooks/connect-your-coding-agent) can look it up, and so can the API on Pro.

## Settle first

• Where does the crew start: a job list, a work order, a text or a printed QR code?
• Does each job in your system have one LibreCam project?
• Who enters the project ID on a new job, and when?
• Should there be a second button for video?

## Data to keep

One new field on each job in your system: the LibreCam project ID. Keep the ID rather than the project's name, because names change.

## The links

| What it opens | Link |
| --- | --- |
| The camera on a project | librecam://action?type=capture&projectId=PROJECT_ID |
| Video on a project | librecam://action?type=record-video&projectId=PROJECT_ID |
| The project | librecam://action?type=project&projectId=PROJECT_ID |
| A new project | librecam://action?type=create-project |
| Search | librecam://action?type=search |

## Build order

### 1. Prove it with one job

Put one capture link, with a real project ID, on a page. Open it on a phone with LibreCam installed and take a photo.

### 2. Store the project ID

Add the field to your jobs and fill it in for the active ones.

### 3. Add the button

Show “Take photos” on every job that has a project ID. On a job without one, show who to ask instead.

### 4. Cover the first day

Next to the button, tell people to install LibreCam and sign in first. A phone without the app can't open the link.

### 5. Add video or a QR code

Use the same link in a second button, or print it as a QR code on the job folder.

## Rules

• Open the link from the person's tap, not on page load. Phone browsers often block the second.
• The link opens the app and carries no sign-in. Who can see a project is set in LibreCam.
• Have the crew check the job name at the top of the camera before shooting.
• Test in the apps your crew uses. Some email and text apps don't make this kind of link tappable, so send people to a page with the button.

## Paste this into Claude Code or Codex

“Read https://librecam.com/agents/playbooks/crew-camera-in-your-app.md and build it for my company. Ask me the questions under ‘Settle first’ before you write any code.”

## Done when

• On an iPhone and an Android phone, the button opens the LibreCam camera with the right job name at the top
• A photo taken that way shows up in that project
• A photo taken in airplane mode uploads after the phone is back online
• A job without a project ID never shows a broken button

## Frequently Asked Questions

### Do I need the API for this?

The links work on every plan. The API on Pro helps when you want your software to create the project and save its ID without anyone typing it.

### Does the crew need LibreCam accounts?

Yes, each person signs in to LibreCam. There are no per-user fees, so adding the whole crew doesn't change the price.

### Can my app show the photos too?

Yes, with the API on Pro. The [job dashboard playbook](https://librecam.com/agents/playbooks/job-dashboard) covers it.

## Put the camera in your crew's hands.

Start Free is $0, with no per-user fees.

---

- HTML version: https://librecam.com/agents/playbooks/crew-camera-in-your-app
- Site guide for agents: https://librecam.com/llms.txt
