# Tutorial 05: Build Client Pages That Update Themselves

This prompt gives WorkGetsDone a home page with the business at a glance, a page for every company, contact, project, task, call and note, and live updates: add a task in one window and it appears in another without a reload.

It continues the app from [Tutorial 03](03-link-crm-tables.md), in the same assistant session. Paste this prompt:

```text
My team can sign in to WorkGetsDone and add and edit records now. What's missing is a good way to look around. Build that next.

Give us a home page that sums up the business at a glance: how many companies, contacts and open projects we have, the tasks due soonest, and the latest calls. From home, let us get to any list in one click.

Every kind of record needs a page of its own, so clicking a row in a list opens that one record. Show how things connect. A company's page shows its contacts with their roles, its projects, and its recent calls. A project's page shows its company, its tasks, its calls and its notes. A contact's page shows their companies, their calls and their notes. Show names everywhere, never just ids, and let us click through from one record to the next.

Keep the pages up to date by themselves. If a teammate adds a task to the project I'm looking at, or logs a call against the company I have open, it should show up on my screen without me reloading.

Keep everything behind the staff sign-in we already have, and keep our current records as they are. Don't add sample records. I'll add a task myself to see it update. Keep the look plain and consistent for now, because we'll brand it in a later step.

When you're done, check what you can with your own access through the platform: every new page is published and needs sign-in, and each record page shows the linked records it should.

Do the whole thing in one go without stopping to ask me. Then tell me where home is, how to get to a company's page, and anything you couldn't make work, including anything that doesn't update by itself.
```
