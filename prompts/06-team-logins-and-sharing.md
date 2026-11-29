# Tutorial 06: Set Up Team Logins and Client Sharing

This prompt gives every company in WorkGetsDone an owner and two sample teammates, so each person signed in sees only their own clients, with company sharing for the admin — then three rounds of fixes close the gaps a side-by-side test turned up.

It continues the app from [Tutorial 05](05-your-brand.md), in the same assistant session. Paste this prompt:

```text
WorkGetsDone looks like ours now. Next, my team. Right now everyone who signs in sees every client. I want each person to see only their own.

Give every company an owner, one of the team. A teammate who signs in should see only the companies they own, and only the contacts, projects, tasks, calls and notes that belong to those companies, in every list, record page, count on home and form dropdown. Make it impossible to open someone else's client by typing its address, not just hidden from the menus.

I'm the admin, signed in as staff-wgd3@example.test. I see everything and can change who owns a company. Let me also share one company with another teammate and take that access back later.

Add two made-up teammates so we can test it: Priya Sample, priya.sample@example.test, and Sam Sample, sam.sample@example.test. Don't set, show or tell me any passwords; I'll set those myself. Make Priya the owner of SAMPLE Kestrel Demo Ltd, make Sam the owner of Northgate Logistics, and leave the other companies with me.

We're at the plan's limit for tables, so do this without adding a new table if you can. Keep everything behind the staff sign-in and don't change any other records.

When you're done, check what you can with your own access: what each of the three of us would see. Do the whole thing in one go without stopping to ask me. Then tell me how to share a company and take access back, and anything you couldn't make work.
```

Signed in as each teammate, the visibility rules held, but the company page itself broke and a second leak turned up. This fix asked for both to be fixed without changing records:

```text
I set Priya's and Sam's passwords and signed in as each of us. The lists are right: Priya sees only SAMPLE Kestrel Demo Ltd and its contacts and project, Sam sees only Northgate Logistics, its contacts and its call, and I see all six companies.

Two problems on the company page, though.

First, the top of the company page is gone for everyone, me included. Priya opening her own SAMPLE Kestrel Demo Ltd sees no company name, no details and no Edit company or Add project buttons, only the sections below. I can't find Edit company either, so I can't share or reassign anything.

Second, typing another person's company address shows that company's Contacts and roles, names and roles included. Priya opening Northgate's address sees Luis Ferreira and Mei Tanaka, and both of them can see the contact on one of my companies. The joined contact list from last time doesn't follow the new rule. The contact page's Companies and roles probably has the same hole.

Fix both so the company page works for the people allowed to see it and shows nothing of a company they aren't allowed to see. Don't change any records. Do it in one go without stopping to ask me, then tell me what you changed.
```

That fixed the top of the page and the leak, but left a broken lookup showing on several pages. This fix asked for those to be removed everywhere:

```text
That fixed it. Typing someone else's company address now shows nothing of it, and Priya and Sam each see their own company page with its name, details and contacts. Edit company is back for me, with Owner and Shared with filled in.

One leftover: a grey box saying "Record Detail", a model id and "No record to display" now shows near the top of the company page and the Edit company form, for everyone. Please remove those broken lookups everywhere they appear, and check the project, contact, task, call and note pages and their edit forms for the same problem, rebuilding their tops the way you did for companies where needed.

Don't change any records. Do it in one go without stopping to ask me, then tell me which pages you changed.
```

The grey boxes were gone, but saving a share failed outright. This last fix asked for sharing itself to work, with a clear message on failure:

```text
The grey boxes are gone, thanks. But sharing doesn't work yet. As me, I opened Edit company on SAMPLE Kestrel Demo Ltd, picked Sam Sample under Shared with and pressed Save changes. Nothing happened: the form stayed open, no message appeared, and Sam still sees only Northgate.

The save request came back with a 422 and this message: "Identity reference 'owner_id' must reference the acting consumer". So it looks like nobody can save a company whose owner is someone else, which blocks sharing, taking access back and reassigning.

Fix it so I can share a company, take the access back and change its owner, while each teammate still sees only their own and shared companies. Also make the form show a clear message when a save fails, instead of doing nothing.

Don't change any records. Do it in one go without stopping to ask me, then tell me what you changed and how to share and take access back.
```
