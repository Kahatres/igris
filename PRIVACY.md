# Privacy policy

Last updated: 2026-12-26

Igris is a personal, self-hosted assistant. Each owner runs it on their own computer with
their own Google Cloud project. The Igris project has no server, collects no data and has no
analytics.

## Google data Igris uses

- **Gmail, read-only:** sort new mail and find tasks and security warnings.
- **Gmail, send:** send only mail that the owner approved.
- **Google Calendar and Google Tasks, read-only:** show the owner's plan.
- **Calendars that Igris created itself:** add and change events there. It cannot change the
  owner's other calendars.

## Where it is kept

On the owner's computer. Bodies of received mail are not stored; the sender, subject,
category and any task found are. Drafts are stored with their text. The Google sign-in is
kept in the operating system's keyring.

## Who else receives it

- The AI model provider the owner configured receives what is needed to sort a mail (sender,
  subject and the start of the body) or to answer the owner's question. Mail sorting uses
  only the owner's Claude subscription.
- Telegram or ntfy, if the owner turns them on, receive notifications that can include a
  sender, a subject or a task.

Nothing is sold, used for advertising, or used by the Igris project to train models.

## Limited Use

Igris's use of information received from Google APIs adheres to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## Removing access

Remove Igris at <https://myaccount.google.com/permissions>. Deleting the Igris data folder
(`~/.igris` by default) removes the local data.

## Contact

Open an issue at <https://github.com/Kahatres/igris/issues>. Do not include personal data.
