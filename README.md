# Porki Commission Manager

Porki is a local-first desktop app for managing art commissions.

Your commission data stays on your device by default. An online account is only needed if you want to use the public page feature at `porki.space`.

## Download

Go to the [Releases](https://github.com/whitebe4st/porki-commission-manager/releases) page and install the latest Windows build:

- `Porki_x.x.x_x64-setup.exe`: normal installer
- `Porki_x.x.x_x64_en-US.msi`: alternative Windows installer

After installing, open Porki from the Start menu or desktop shortcut.

## First-Time Setup

When you open Porki for the first time:

1. Create your local profile inside the app.
2. Start adding commissions.
3. Everything is saved locally on your device automatically.

You do not need an online account to use Porki as a private commission tracker.

## Basic Workflow

### Add A Commission

Use `Add` to create a new commission.

You can set:

- client handle
- commission type
- price and currency
- due date
- notes and references
- progress steps

New commissions land in the queue and can be moved across statuses later.

### Organize Commissions

The board is split into status columns such as:

- queue
- in progress
- waiting on client
- delivered

You can drag cards to reorder them inside a column and move them between columns.

### Track Payment

Inside each commission you can update the paid amount. This is useful for deposits, partial payments, and fully paid work.

### Track Progress

Each commission can have a step checklist such as:

- sketch
- lineart
- render
- revision

Porki calculates progress from the completed steps.

You can also save step lists as reusable presets and apply them to future commissions.

## Public Page Feature

Porki can publish a client-safe queue page to the web.

Example:

- `https://porki.space/u/yourhandle`

This is optional.

### What The Public Page Shows

Only commissions marked as public are shown there.

It is meant for safe queue visibility, such as:

- queue position
- status
- progress percentage
- commission title

Private commissions stay out of the public page.

### How To Enable It

1. Open the `Public` tab in Porki.
2. Click `Connect account`.
3. Sign up or sign in with your email.
4. Confirm your email if needed.
5. Claim your public handle.
6. Mark the commissions you want to show as `Public`.

After that, Porki syncs public-safe commission changes automatically.

### If Your Handle Is Already Taken

Porki will ask you to choose a different public handle.

Your local app data stays the same. Only the public web handle needs to change.

## Public/Private Tracking

Each commission has a simple public/private toggle.

- `Private`: hidden from the public web page
- `Public`: included in your public queue page

If a commission is public, later changes such as status, progress, and ordering are synced automatically.

## Queue Preview Inside The App

The `Public` tab inside Porki shows an in-app preview of your public queue.

From there you can:

- preview what clients will see
- open your real web page
- copy your public page link

If you have not connected an account yet, the preview stays locked until you do.

## Updates

Porki supports in-app updates.

When a new version is available:

1. Porki checks for updates when the app opens.
2. An `Update` button appears only if an update is ready.
3. Click it to install the update.

If there is no update, nothing extra is shown.

## Notes

- Porki is local-first, so reinstalling Windows or deleting the local app data can remove your private commission database if you did not keep your own backup.
- The public page is not a full cloud backup of your app data.
- Only public-safe commission information is synced to the web feature.

## Support

If something looks wrong in the public page or updater flow, check the latest release first and make sure you are on the newest version.
