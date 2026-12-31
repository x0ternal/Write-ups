# Title: INSECURE ADMIN BOOTSTRAP - CLIENT-SIDE CHECK ALLOWS UNAUTHORIZED ADMIN REGISTRATION

## Little Backstory
My Big brother who is a former full-stack developer from [REDACTED] company, built a website hosted on Vercel.
The Website's purpose is to organize, automate and record the store's customers, sales, debt, payments, and overall reports.

I got interested on that and asked for my big brother to do a vulnerability research on it, in which he accepted (Evidence is provided below).
It is also for me, a good opportunity to learn and to actually do a security research.

I also asked my mom which is the one running the store, if I can do that. She replied "Yes." (I can't get an evidence of this because I asked my mom in person).
Now I already have a permission from both the developer and the business owner to test the site.

## Evidence Of Permission
From Big Brother (Developer):
![Big brother](../image/Bigbrotherevidence.jpeg)

## Scope 
No formal scope was defined; testing was self-limited to passive observation with limited manual testing
(e.g. a single login attempt) that did not affect real data.

# Summary
The store's web application grants administrator privileges to whichever account is registered first, with the "Create Admin" screen appearing when the application detects that no admin account currently exists. This check was observed to intermittently appear in place of the normal login screen, and inspection of the client-side IndexedDB database confirmed that the users, debts, and payments stores were empty at the time, matching the screen's own text indicating it was treating the account as the first one. The application also has offline-capable functionality that activates only after a user has logged in at least once; whether this offline behavior directly contributes to the admin-bootstrap condition, or whether the two are separate aspects of the app's architecture, is still being investigated.

**Note:** The application is intended for authorized store personnel. Public account registration is not part of its intended functionality.

# Severity: **Potentially Critical (Pending Verification)**
If someone manages to trigger the "no admin exists" condition, they get full admin access without needing any account or password first. That part is always serious.

But right now, I'm not 100% sure how easy or common it is to actually trigger that condition in real use. It might only happen in rare situations, or it might happen more often than expected. I'll confirm this once I dig deeper into the code.

# Affected Component
The bug is in the account registration flow, specifically the part that decides whether to show the "Create Admin" screen. When this screen appears and someone creates an account through it, that new account becomes a real, fully working admin account, not a limited or fake one. This means it can read whatever customer, sales, debt, and payment data has already synced to the server at that point.

I confirmed this using the main admin account, which my big brother gave me permission to use, so I could check what a newly created admin account is actually able to see and do. I also saw that there are already 3 accounts registered on that website. That's why the "You're the first visitor, register an admin account." on a first session is interesting and yet critical.

For now, I'm only confirming the structure of the issue (that a fresh admin account gets real access to synced data), I'm not digging into how deep that access goes (e.g. editing/deleting) until I get more specific permission for that kind of testing.

# Methodology / Investigation Process
## 1.1
When I saw the register an admin account page, It got me interesting so I dug deeper. At first, I thought that this is the very first account. But then I saw my big brother logging in one account and then saw three accounts already registered including the Main admin. 

In my mind, I was confused. But then I realized that it is a critical vulnerability since it can lead to privilege escalation, data theft, deletion and some unknown methods a criminal might use if they get an access.

I then told to my Big Brother to investigate it further and he accepted.
## 1.2
I opened the website but the Create Admin page wasn't showing up this time. I tried logging in using our family's last name and a guessed password, just to see what would happen, but it didn't work. The error only said "Wrong Username or Password" without showing any remaining attempts, so I speculated that there might be no rate limiter, meaning a dictionary brute-force attack could be possible if someone had a predictable username.

Update:
I later confirmed in the code that this wasn't the case, there is actually a rate limiter in place (5 attempts, then a 60 second cooldown). So this specific concern turned out to be a non-issue, but it was part of my thought process at the time.
## 1.3 
I opened the source code and didn't find anything significant.
I opened and inspect the Application Panel and found many typical things found in websites including the css, javascript and so on. I checked the storage but I have found nothing even the cookies. The Local, session, cache storages and IndexedDB, I have found nothing on that which is expected for a secured website.
## 1.4
While waiting for my order on a small restaurant, I'm sitting in the chair while thinking about it. I think through it hard "What if the front-end code is getting an information on the database if there are any users, if there is no user, then it will show Create admin because you're the first person who visited the side? The front-end code is trying to get an information through a likely local hosted database in which the website can't tell because the user's data isn't synced on the server itself because it's being used offline(Can be used after logging in)?". I then viewed and scanned the css and javascript codes.
## 1.5
I found many things: Look at it on [Root Cause]
About the Create Admin Page and the Brute-Force password crack hypothesis (Update on Methodology / Investigation Process 1.2). Which made my observation and how the website functions changed drastically.
About the actual create admin function, It changed the structure I made in my head on what this website does when checking if there is already a user on the database or no.
## 1.6
I stopped because it's already new year so I spent time with my family instead of "locking in" with this even though I'm really intrigued, interested and curious.

# Root Cause
## Create admin page
These is what I found using AI to review these codes:

- The Literal code that shows "Create Admin"
>    var Cf = async () => await B.users.count() > 0

`B` is the Dexie wrapper around IndexedDB — `B.users` is that `users` store you saw in Application tab. `Cf()` just asks: "does _this browser_ have any cached user rows?" Nothing more.

That `Cf()` result feeds straight into the screen router:
>    n = fa(async () => ({ sessionId: t, user: await Tf(), isNew: !await Cf() }), [t])

`isNew` = true when local `users` is empty → renders the Setup/"Create Admin" screen. `isNew` = false → renders Login.

## The actualy "Create Admin" Function is this:
> async function Ef(e, t) {
>   ...
>   return await B.transaction("rw", B.users, async () => {
>     if (await Cf()) throw new V("error.ownerExists")
>     await B.users.add(o)
>   })
> }

## Brute-Force Password Cracking
 - I found out that it has a limiter
 >  var vf = 5, yf = 6e4  // 5 attempts, 60000ms = 60s lockout
 > ...
 > e.failedAttempts += 1
 > e.failedAttempts >= vf && (e.failedAttempts = 0, e.lockedUntil = Date.now() + yf)

So it really has a limited number of attempts. But it's not showing how many attempt you have in the login page.

# Proof of Concept
![Create Admin screen](../image/createadminscreen.jpeg)

This screenshot shows the "Create Admin" screen showing up instead of the normal login screen. The text says "This is the first account," which means the app thought there was no admin account yet at that moment. I also checked the IndexedDB (`tindahan-db`) and saw that the `users`, `debts`, and `payments` data were empty at that time, which matches what the screen was saying.

![Not logged in user can't access it offline](../image/notlogged.jpeg)

This screenshot shows that if a user isn't logged in once in the website, it will return them nothing because you can only access it after you logged in. Using the cache to do it.

I don't know yet the exact steps to make this happen again on purpose. This is just what I saw happen during normal use and investigation.

# Remediation
Based on my findings on this one, the main problem is that the application relies on the browser's local IndexedDB databse to know whether an admin account already exists. This should not be trusted because the local browser data can be empty even when accounts already exists somewhere else. Worse, they changed the data on the local browser itself if it's possible.
## Recommendations:
1. Check the admin accounts using the vercel server itself
2. Restrict the initial admin registration
   The create admin page should only be available when the server confirms that there is no main admin account has been created yet
3. Prevent Multiple Admin Registrations
   Because many admins can often lead to a mess. It will be much easier for an attacker to do a privilege escalation if there are already many admin accounts.
4. Handle the offline situations properly
   If the application can't verify if the admin account already exist (Don't trust the local database) because the device is offline or the server is unreachable, it should not automatically show the create admin page.
## Overall
The application or website should rely on the server when checking whether an admin account exists, instead of trusting the client's local database. This will prevent users from getting the create admin page.

# What still needs investigation
1. I haven't established whether the server accepts unauthorized administrator registration when existing administrator accounts are already present.
2. What happens when that queued registration reaches the server?
