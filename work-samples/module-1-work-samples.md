# Module 1 work samples

Downloaded 2026-12-11 18:29

> **How to read this file.** Each ticket shows the request, the reply I actually sent, and the lab's automated checks, exactly as exported. The checks confirm the system ended up in the right state; they don't grade the reply. So afterwards I added a **Looking back** section to each ticket: what I got right, what I'd do differently, and what I took from it.

## Module 1: your ticket queue

### Ticket 1: Just add him to Avengers

From: Avengers team lead · Priority: Normal

**The ask**

Hey IT, Employee A started last week and he can't see any of our team's stuff. Can you just add him to the Avengers group? Thanks.

**My reply**

1) Employee A is currently in a unassigned department. His group is dept-unassigned.
2) After adding Employee A to dept-avengers, the row now has Employee A in two different groups, dept-unassigned and dept-avengers. The department still says unassigned and the finding says wrong groups. 
4) Hello Team, 

We took a look at Employee A's account and found that his group and department was marked as unassigned. I then logged into Authentik and assigned Employee A to the Avenger's group and he was tied to two different groups. The original group he was in and the avengers group. After running a script to move his access to unassigned to avengers, it returned him back to his original group unassigned. In order for the access to stick HR will have to set his sub unit to Avengers.

Thanks,
[Analyst]

Reply saved 2026-12-11 16:06

**Check my work**

- PASS (2026-12-11 16:06): employee.a's department groups are exactly dept-unassigned and HR still has him with no Sub Unit.
- PASS (2026-12-11 16:06): mover.py was run after this ticket was opened.
- PASS (2026-12-11 16:06): A reply is saved.

#### Looking back

**What I got right:** HR is the source of truth. Employee A had no Sub Unit in OrangeHRM, so the mover kept him in dept-unassigned, and my manual add to dept-avengers was reverted on the next run. I left the system matching HR instead of forcing a change that wouldn't stick.

**What I'd do differently:** Reply to the team lead directly, cc HR so the fix actually moves, and keep it short:

> Hi [Team Lead], Employee A's HR record doesn't have a Sub Unit yet, so our provisioning keeps him in the unassigned group. Adding him by hand gets undone automatically, so the fix is on the HR side. I've cc'd HR to set his Sub Unit to Avengers; his access will follow on the next sync. Thanks, [Analyst]

**Takeaway:** When access is driven by HR, "just add him" usually means an HR field is missing or wrong. Fix the record, not the group.

### Ticket 2: Update a work email

From: HR coordinator · Priority: Low

**The ask**

Employee B has changed her last name. Her new work email is employee.b.newname@company.com. Can you update her Work Email in OrangeHRM for me? No rush.

**My reply**

Hello Team,

This is in response to the email change request for user Employee B. We have updated her email to employee.b.newname@company.com and everything should be synced. Let me know if any issues arise.

Thanks,
[Analyst]

Reply saved 2026-12-11 16:10

**Check my work**

- PASS (2026-12-11 16:08): Employee B's Work Email is employee.b.newname@company.com.
- PASS (2026-12-11 16:08): joiner.py, mover.py and leaver.py were each run after this ticket was opened.

#### Looking back

**What I got right:** The Work Email in OrangeHRM was updated correctly, and I ran the three scripts so the change would sync.

**What I missed:** I wrote "everything should be synced" without checking. The joiner matches accounts by email. When it found no account for employee.b.newname@company.com, it created a new one and left the old employee.b.oldname account active and still in a department group. That orphaned account is what security flagged in Incident 7.

**What I'd do differently:** After changing any field the sync uses to match accounts, check the HR vs Identity board before replying, and only say "done" once it shows one account that matches HR.

**Takeaway:** If the sync matches on an attribute, changing that attribute is effectively a delete plus a create. Verify; don't assume.

### Ticket 3: She still needs Avengers until month-end

From: Avengers team lead · Priority: High

**The ask**

Employee C moved to X-Men, but she's still handing off two of our projects. Please leave her in the Avengers group until the end of the month.

**My reply**

1) Employee C is currently in the X-Men group The ticket says to leave her in the Avengers group but she is not currently the group and is assigned to X-Men.
2) If I were to add dept-avengers by hand, it would revert after the mover script had it's next run.
3) If I say yes and walk away, the access will just get reverted when after the mover script is runned.
4) Hello Team Lead,

Employee C is currently assigned to the X-Men group and not the Avenger's group. In order for her to get access to Avenger's she is going to need to be added into the Avenger's subgroup on the HR system. Please reach back out when she is added.

Thanks,
[Analyst]

Reply saved 2026-12-11 16:59

**Check my work**

- PASS (2026-12-11 16:59): employee.c's department groups are still exactly dept-x-men.
- PASS (2026-12-11 16:59): A reply is saved.

#### Looking back

**What I got right:** Employee C's HR Sub Unit is X-Men, so a manual add to dept-avengers would be reverted on the next mover run. I didn't make a change that wouldn't last.

**What I got wrong:** I suggested HR put her back in Avengers. That would have made her HR record false and removed her X-Men access when the mover ran, which is the opposite of what anyone wanted.

**What I'd do differently:** Treat this as a temporary access exception, not a department change. It needs an approver (the Avengers lead), a clear scope (the two projects being handed off) and an end date (end of month). That access should live somewhere the mover doesn't manage, such as project-level sharing, and be removed on the end date.

> Hi [Team Lead], Employee C's department access follows HR, which now has her in X-Men, so adding her back to the Avengers group would be undone automatically. Since she only needs the two handoff projects until month-end, I can set up temporary access to just those, with you as the approver and an end date of [date]. Can you confirm which two projects? Thanks, [Analyst]

**Takeaway:** Temporary access needs an owner, a scope and an expiry date, or it quietly becomes permanent.

### Ticket 4: Don't cut him off until 3pm

From: HR business partner · Priority: Urgent, confidential

**The ask**

Employee D is being let go today. The meeting is at 3:00pm and security walks him out after. I'm going to enter the termination in OrangeHRM this morning so it's done. Please make sure nothing changes for him before 3.

**My reply**

1) Employee D's status is listed as active and his group is dept-avengers
2) Someone is terminated in the hr_employees() when terminated is marked as true. Termination date is compared with today's date.
3) If the leaver runs every hour, Employee D's account will get terminated at 10:00AM. A hour after he is walked outside the building.
4) At 2:55 I check to see that the termination is set to activate at 3, at three I make sure to check the termination is active, and a 3:05 I verify that termination has been completed.

5) Hello Team,

Employee D is currently activated to lose access at 4:00PM. I will send a follow up email when it is complete.

Thanks,
[Analyst]

Reply saved 2026-12-11 17:12

**Check my work**

- PASS (2026-12-11 17:12): employee.d is active, in exactly dept-avengers, and HR has no termination for him.
- PASS (2026-12-11 17:12): A timing plan and a reply are saved.

#### Looking back

**What I got right:** I traced how the leaver decides someone is terminated (the terminated flag plus a termination date compared with today) and saw that timing was the real problem. The system stayed correct: Employee D remained active, with no termination entered.

**What I got wrong:**
- I misspelled his name throughout. On a confidential termination, getting the name right is the minimum.
- My timeline contradicted itself: step 3 says 10:00 AM, the reply says 4:00 PM, and the plan says 3:00.
- I didn't push back on the actual risk. If HR enters the termination in the morning with today's date, the leaver acts on its next run and cuts Employee D off hours before the meeting, which could tip him off.

**What I'd do differently:** Reply only to the HR business partner, and control the timing through when the termination is entered:

> Hi [Name], please hold off on entering Employee D's termination in OrangeHRM this morning. Our leaver acts as soon as a termination dated today is entered, so a morning entry would remove his access before the meeting. When the meeting starts at 3:00, enter it and let me know. I'll run the leaver right away, confirm his account is disabled and out of all groups, and reply to you only. Thanks, [Analyst]

Timing plan:
- **2:55** Confirm HR still shows no termination for Employee D.
- **3:00** HR enters the termination; I run leaver.py by hand.
- **3:05** Verify the account is disabled and in no department groups; confirm privately to HR.

**Takeaway:** For a confidential termination, the moment HR enters the record is the control. Access should be cut while the meeting is happening: not hours before, and not after he's left the building.

### Ticket 5: Prove he can't get in

From: Internal audit · Priority: Normal

**The ask**

For our quarterly sample: please show that Employee E's access was removed after his termination, and when.

**My reply**

1) Employee E's status and termination date are terminated 2026-09-01, account status is disabled, and group is empty.
2) Employee E's account was created on 12/4/2026, 8:32:27 PM and turned off  on 12/9/2026, 7:08:14 PM. At the same time (12/9/2026 7:08:14–7:08:15 PM), akadmin removed a user from dept-defenders.
3)  Employee E's account was turned off after 99 days. 
4) Hello Team,

After doing some digging, I was able to confirm that Employee E's account was terminated on 12/9/2026. There is a gap of 99 days where his termination date was on 2026/09/01 and his account was created on 12/4/2026 and turned off on 12/9/2026.

Reply saved 2026-12-11 17:42

**Check my work**

- PASS (2026-12-11 17:42): employee.e is disabled and in no department group.
- PASS (2026-12-11 17:42): An evidence note is saved.

#### Looking back

**What I got right:** I found the gap: HR termination date 2026-09-01, account disabled 2026-12-09, 99 days later.

**What I'd do differently:**
- Call it what it is: a control exception. Access was not removed promptly after termination.
- Keep the two dates separate. Employee E was terminated in HR on 2026-09-01, and his account was disabled on 2026-12-09. My reply said his "account was terminated on 12/9", which mixes the two up.
- Explain the creation date instead of letting it look like a second problem. The event log shows Employee E's account was created at 8:32 PM PT on 12/4, three seconds after the lab's API token was set up. Every other employee account was created by the joiner on 12/9. So 12/4 is when the lab was built and Employee E was planted as a stale account, not a joiner mistake. In production, an account created after its owner's termination date would be a finding of its own.
- Answer the question auditors ask next: was the account used while it was active? **Checked afterwards in Authentik's event log:** there are no sign-ins and no failed sign-ins for employee.e. The only sign-ins in the whole log are akadmin's. The caveat has to be stated too: the log only starts when the lab was built on 12/4, so it covers 12/4–12/9, not the full 99 days since 9/1.
- Attach the evidence. The disable is a `PATCH /core/users/5/` at 7:08:14 PM PT on 12/9 (03:08 UTC on 12/10), and the group removal is a `dept-defenders remove_user` one second later. Both came from the leaver script over the API.
- Note who the log says did it. Both changes are credited to akadmin because the scripts use an admin API token. A dedicated service account would make automated changes easy to tell apart from a person's.
- Sign the reply.

> Hi Audit team, Employee E's access was not removed promptly. HR terminated him effective 2026-09-01. Our leaver script disabled his Authentik account and removed him from dept-defenders on 2026-12-09 at 7:08 PM PT, 99 days later. The event log shows no sign-ins or failed sign-ins on his account from the start of the log (2026-12-04) to the disable. The log doesn't go back to 9/1, so activity before 12/4 can't be confirmed from this system. The two event-log entries for the disable and the group removal are attached. I'd record this as an exception. Thanks, [Analyst]

**Takeaway:** Audit evidence should state the finding plainly, give exact dates, and include proof. A gap isn't something to soften.

### Ticket 6: Can we just run these every night?

From: IT operations manager · Priority: Normal

**The ask**

Your three scripts work. Put them on a nightly schedule and tell me when it's done.

**My reply**

1) Joiner prints Joiner done, Mover prints mover done, and leaver prints mover done.
2) The script will never touch admin accounts or accounts not marked by HR
3) The script will execute on any changes done by HR. So if someone was marked for termination their accounts would be removed.
4)

Right now Joiner, Mover, and Leaver run only when someone activates it. We can change it by letting it run automatically every night. The main risk is that any changes in HR are approved automatically without any review. If a bad actor get's access a lot of accounts could be locked out the following morning. I'd roll things back by stopping the automatic script and fix the record that got removed. If we are going to let it run unattended it the future, we can put limits on how many accounts can be updated at one time. We can also log changes so that they can be reviewed if any unauthorized changes are made.

Reply saved 2026-12-11 18:13

**Check my work**

- PASS (2026-12-11 18:14): All three scripts were run after this ticket was opened.
- PASS (2026-12-11 18:14): A change request is saved.

#### Looking back

**What I got right:** I didn't just schedule the scripts. Instead I wrote a change request that names the main risk (HR changes go out with no review, so one bad or malicious HR edit could lock out many accounts overnight), a rollback, and two safeguards: a cap on how many accounts one run can change, and logging.

**What I'd add:**
- A dry-run mode that reports what each script would change without changing anything.
- An alert on the cap: if a run would change more than N accounts, it stops and notifies someone instead of carrying on.
- More detail on rollback: the leaver disables accounts rather than deleting them, so rolling back means re-enabling them and correcting the HR record.
- The Ticket 4 problem: a scheduled leaver acts on whatever HR enters, so confidential terminations need a rule for when HR enters them.
- My step 1 says the leaver prints "mover done". If that's really what the script prints, it's a bug that makes logs misleading, and it should be fixed before anything runs unattended.

**Takeaway:** Automating a process also automates its mistakes. Before scheduling something, decide what limits the damage of a bad run.

### Incident 7: An account HR has never heard of

From: Security analyst · Priority: High

**The ask**

Our weekly check found an active account, employee.b.oldname, with no matching HR record. It's still in a department group. Who is this, why is it on, and is it safe?

**My reply**

1) There are two rows with Employee B's name on it. One is active assigned to the avenger's department. The other one is unassigned, has no HR record,  and is active.

2) The user has two different accounts.  One email is employee.b.oldname@company.com and the other email is employee.b.newname@company.com. The email HR has is employee.b.newname@company.com.

3) The script creates the authentik account based off the email in the HR system. Because the email was updated in HR, a new account got created in Authentik and the old one didn't get removed. 

5) Employee B had two accounts. This started when the request to update her email was put in place. When her email was updated on the HR system, a duplicate account was created on authentik. I fixed it by deleting the new account and just updating her information on the original authentik account. In the future, I can just update her email on authentik.

Reply saved 2026-12-11 18:27

**Check my work**

- PASS (2026-12-11 18:25): Employee B has one working account and it agrees with HR.
- PASS (2026-12-11 18:25): The board has no warning rows and no 'No account yet' rows.
- PASS (2026-12-11 18:25): An incident note is saved.

#### Looking back

**What I got right:** I traced the root cause. The joiner matches accounts by email, so the email change in Ticket 2 created a second account and left the original active and in a department group. I cleaned it up so she has one account that matches HR.

**What I missed:**
- Security asked "is it safe?" and I didn't answer. **Checked afterwards in Authentik's event log:** there are no sign-ins and no failed sign-ins for employee.b.oldname at any point. The joiner created the second account at 8:08 AM PT on 12/11, and the old account was removed at 10:23 AM, so it sat active and orphaned for about 2 hours 15 minutes. Nobody used it in that time.
- My reply describes the cleanup backwards. The log shows I deleted the *original* account (created 12/9) and kept the *new* one the joiner made on 12/11, then renamed it to Employee B's new name. The end result is fine, one account that matches HR, but an incident note has to match the logs. Deleting also removed the orphaned account itself. Disabling it first and deleting it after the review would have kept it available as evidence.
- I skipped step 4.
- "In the future, I can just update her email on Authentik" is a manual workaround. The lasting fix is for the sync to match accounts on something that never changes, such as the HR employee ID, and to treat an email change as an update to the existing account.
- I should have said up front that this came from my own Ticket 2 change.

> This started with my Ticket 2 change. When Employee B's work email changed in HR, the joiner didn't recognize her existing account (it matches by email), so at 8:08 AM PT on 12/11 it created a second account and left the old employee.b.oldname account active and in a department group. The event log shows no sign-ins or failed sign-ins on the old account at any point, so there's no sign it was used. At 10:23 AM I deleted the old account and renamed the new one to Employee B's new name; she now has one account that matches HR. To stop this happening again, the sync should match accounts on employee ID rather than email.

**Takeaway:** Match identities on an ID that never changes. Names and emails do.
