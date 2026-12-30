# MIT-VisionAuth: Admin Dashboard

System-wide administration for MIT-VisionAuth (MIT AoE).

**Status:** requirements document. Items describe what the dashboard should do, not what is already built.

## Who can access
- Admin and authorised teammates only, signing in with a verified college email.
- Roles are stored in a roles table that **only an admin can edit** (table still to be created).
- The database (RLS and RPCs) must enforce access. Hiding buttons in the browser is not enough.

## Required access

| Data | View | Add | Edit | Delete / deactivate |
|---|---|---|---|---|
| Roles and admin users | Yes | Yes | Yes | Yes |
| Departments, divisions, batches | Yes | Yes | Yes | With reason and proof |
| Subjects and teaching assignments | Yes | Yes | Yes | With reason and proof |
| Faculty | Yes | Yes | Yes | With reason and proof |
| Students and photos | Yes | Yes | Yes | With reason and proof |
| Face embeddings | Status only | Regenerate | No manual edit | With the photo |
| Attendance sessions and marks | Yes | No | Correction with reason | No |
| Settings (75% policy, semester dates, holidays) | Yes | Yes | Yes | Yes |
| Audit logs | Yes | Automatic | No | No |

## What an admin should be able to do

### Users and roles
- Add or remove admins and teammates.
- Assign HOD, faculty and student roles, and set each HOD's department.

### Academic setup
- Add and edit departments (including the 4-digit PRN code), divisions, batches and subjects.
- Theory and lab course codes are separate, ending in `T` or `L`.
- Carry out annual table updates, with a reason and proof for each change.
- Step in on promotions (FY → SY → TY → Final Year) and faculty assignments when an HOD cannot. These are normally HOD tasks.

### Dataset quality
- View registration and dataset status for every student.
- Flag blurry, black or false images and request a re-capture.
- Find students with fewer than 8 photos or missing embeddings.

### Attendance policy
- Set the thresholds (default 75%, and 65% with medical, OD or leave), semester dates and holidays.

### System health
- Check database, storage and egress use against the Supabase Free Plan (0.5 GB database, 1 GB storage, 5 GB egress).
- Check email delivery (Brevo) and failed uploads.
- Confirm that class photos are purged after 36 hours.

## Security rules
- Never put the Supabase service role key or SMTP password in front-end code or the repository.
- Log every change with who, when, old value, new value, reason and proof.
- Handle student data in line with recorded consent (DPDP), including guardian consent for under-18s.
