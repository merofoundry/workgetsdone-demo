# Tutorial 06: Make Your App Look Like Your Company

This prompt gives WorkGetsDone its own look — a navy header with the name, teal buttons and links, an off-white background and one font on every page — then fixes button contrast and two display bugs through a round of testing with sample records.

It continues the app from [Tutorial 05](05-live-client-pages.md), in the same assistant session. Paste this prompt:

```text
WorkGetsDone has pages for everything now, linked together, and they update by themselves. Two things are left before I show it to the team.

First, files on notes. When someone adds or edits a note, let them attach a file to it. Show the file right there on the note's page, with a way to open or download it.

Second, make it look like ours, not the default look. Our colours are deep navy #1B2A41 for the header, teal #2A9D8F for buttons and links, and a warm off-white #FAF7F2 for the background. Use one clean, readable font. Put the WorkGetsDone name in the header on every page. Carry the look through every page and form consistently, not just home.

While you're in there, two small fixes from last time: a project's page should show its company, and a company's contacts and roles should show each contact's name, not just the role.

Keep everything behind the staff sign-in, and keep our current records as they are. Don't add sample records. I'll attach a file to a note myself.

When you're done, check what you can with your own access: every page still published and needing sign-in, and the note page ready to show a file. Do the whole thing in one go without stopping to ask me. Then tell me how to attach a file, and anything you couldn't make work.
```

Signed in and checking it, the buttons were hard to read and the contact names were still missing. This fix asked for a readable teal, real sample records to check against, and another look at the contact names:

```text
Thanks. Two things before I show the team.

The button labels are hard to read on the teal. Make every button easy to read on every page and form: white labels on a darker shade of our teal, and use that same darker teal for link text so links don't need underlining. Check the contrast numbers and tell me the shade you picked.

Then let's see the two fixes working with real records. Add a small set of clearly made-up sample records: one new company, two contacts who work there with their roles, and one project for that company. Then check, with those records, that the project's page shows the company's name and the company's page shows each contact's name next to their role. If either still doesn't show, fix it and check again.

Leave the file attachment part as it is for now. We're checking with the platform team how staff should upload files.

Keep everything behind the staff sign-in, and don't change any other records. Do it in one go without stopping to ask me. Then tell me the names of the sample records, the shade you picked, and what you checked.
```

The buttons read well after that, but the company page still showed each contact's role without their name. This fix asked for the name to come first, with a couple of small display cleanups:

```text
I signed in and checked with your sample records. The buttons read well now, and the project page shows SAMPLE Kestrel Demo Ltd as its company. Thanks.

The company page still doesn't show the contact names. Under Contacts and roles it only says "Role: Sample sponsor · Main contact: true" and "Role: Sample budget approver · Main contact: false". Make each line show the contact's name first, linked to their page, then their role. If the lookup can't work, store the name on the link record, and keep it in step when a contact's name changes so it never goes stale.

While you're there, show "Main contact" as a short label on that person's line instead of true or false, and don't show "Archived: false" on record pages.

Don't change any other records. Do it in one go without stopping to ask me, then tell me what you changed.
```

That fix made the contact names disappear entirely. This last fix asked for the section to be rebuilt without a list nested inside another list:

```text
I checked SAMPLE Kestrel Demo Ltd's page signed in. It's worse now: the Contacts and roles section is completely empty, with no names and no roles. The Projects section on the same page works, and so does the company on the project page.

My guess is that a list inside another list doesn't show on the signed-in site: the inner contact lookup inside the outer contact role list. Rebuild that section without a list inside a list. For example, use a single joined source that already has the contact's name and role on each row, if the platform has one, and repeat over that. Do the same on the contact page's Companies and roles section.

Check it with your own access as far as you can, don't change any records, and do it in one go without stopping to ask me. Then tell me how you built it.
```
