# jml-lab: Joiner-Mover-Leaver Automation

Python scripts that keep an identity provider (**Authentik**) in sync with an HR system (**OrangeHRM**). HR is the source of truth: when someone is hired, transfers, or is terminated in HR, these scripts make identity match.

> **Where I built it:** In a personal lab environment, not in production.

---

## What it does

| Script | Lifecycle event | What it changes in Authentik |
|---|---|---|
| [`joiner.py`](joiner.py) | New hire in HR | Creates the account and adds it to the department's group (`dept-<department>`). Turns the account back on if the person is a rehire. |
| [`mover.py`](mover.py) | Department change in HR | Adds the new department's group **and** removes every group the user should no longer have. |
| [`leaver.py`](leaver.py) | Termination in HR | Disables the account and removes all of its group memberships. |

All three scripts are **idempotent**: they only change what's out of sync. If you run them again on a clean environment, they print only `... done.`

## What it runs on

- **OrangeHRM 5.8.1**: the HR system and authoritative source.
- **Authentik 2026.8.5**: the identity provider.
- **`jml_common.py`**: a helper module that the lab provides. It reads employees from the OrangeHRM database and calls the Authentik API (`ak_create_user`, `ak_add_to_group`, `ak_remove_from_group`, `ak_set_active`, and so on). I wrote the joiner, mover and leaver logic on top of it.

## The starting point

Before I changed anything, I compared HR against identity. There were 11 employees and two kinds of problems:

- **10 new hires with no account.** They couldn't work on day one.
- **1 terminated user who could still log in.** Martin Li was terminated in HR on 2026-09-01, but his Authentik account was still active and still in `dept-defenders`.

That second finding was the most dangerous row on the screen. A person who no longer works here still had working credentials and department access, and nothing in HR would ever take them away. That's exactly the kind of account behind insider incidents and failed audits.

## How I built it

The joiner and mover were mostly scaffolded, so I filled in the key lines: creating the account and assigning its group in the joiner, and the group-removal loop in the mover. I wrote the leaver from step-by-step comments, keeping the checks in order: skip anyone not terminated, skip anyone with no account, disable the account, then strip the groups.

The mover was the hardest part. The code wasn't the hard part. The problem behind it was. People are always changing departments, getting promoted or moving into new roles, and organizations usually remember to *add* the new permissions but forget to *remove* the old ones. The mover is there so that someone who has held many roles over the years doesn't build up access from every one of them. Getting it right means thinking about what a user should lose, not just what they should gain.

## The bug I fixed: access creep

When an employee (Kate Bishop) moved from Avengers to X-Men in HR, the original mover script gave her `dept-x-men` but never took away `dept-avengers`. Nothing broke. She could do her new job, but she could still do her old one too. Repeat that for every transfer over a few years and you get users who hold access from every team they've ever been on. That's **access creep**, and it violates least privilege.

My fix (TODO 3) loops over the user's current groups and removes any group that isn't the one HR says they should have:

```python
for group in has_now:
    if group != should_have:
        ak_remove_from_group(user, group)
```

After the fix, Kate kept only `dept-x-men`. A second run changed nothing.

## The result

| | Before | After |
|---|---|---|
| New hires without an account | 10 | 0 |
| Transferred users with leftover groups | 1 (after the transfer) | 0 |
| Terminated users still active | 2 (Martin Li, Jessica Jones) | 0 |
| **HR vs Identity findings** | **11 rows with problems** | **11 rows, 0 findings** |

## Run order

1. **Leaver** first, so terminated users lose access before anything else runs.
2. **Joiner**, to create accounts for new hires.
3. **Mover**, to correct group membership for transfers.

In the lab I ran them by hand from a dashboard. Before every run, I checked the HR vs Identity comparison so I knew what should change.

## What I'd improve for a real company

- **Scope removals to department groups.** Right now the mover and leaver remove *every* group that isn't the department group. In a real environment, users also hold groups that aren't tied to HR (all-staff, VPN, app-specific groups), so I'd only touch groups that start with `dept-`.
- **Run on a schedule** instead of by hand, and run the leaver as soon as HR records a termination.
- **Log every change** (who, what, when, and which HR record triggered it) for audit evidence.
- **Add a safety check** before bulk disables, for example stopping if a single run would disable more than a set number of accounts. That protects against bad HR data.

## How this maps to enterprise IAM platforms

I built this in Authentik. The same concepts appear under different names in other platforms. This is a concepts map, not a claim of hands-on experience with each one.

| What I built | Microsoft Entra ID | Okta | SailPoint IdentityIQ |
|---|---|---|---|
| OrangeHRM as the source of truth | HR-driven (inbound) provisioning | HR app as the profile source | Authoritative application |
| `joiner.py` | Joiner workflow (Lifecycle Workflows) | User created from the profile source | Lifecycle event: Create |
| Department → group | Dynamic membership group | Group rule on the department attribute | Role assignment rule |
| `mover.py` group removal | Mover workflow / dynamic group drops the user | Group rule removes the user | Lifecycle event: Attribute Change |
| `leaver.py` | Leaver workflow: disable account, remove groups | Deactivation driven by the profile source | Lifecycle event: active → terminated |

---

