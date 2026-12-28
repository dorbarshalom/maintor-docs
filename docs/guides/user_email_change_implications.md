# User Email Change Analysis & Procedure: Account "עברון"

## Executive Summary

| Field | Value |
| :--- | :--- |
| **User ID** | `rQ493m1FRMfUhZI9GXWu` |
| **Account ID** | `8abpAfBhcFXnPXpVi56WHguST9e2` (Name: **עברון**) |
| **Site ID** | `Lz0hANrPdLS6XFPA2Pk7` (Name: **עברון - מפעל מיון**) |
| **User Name** | גל מאור (Gal Maor) |
| **Current Email** | `veridis.environment@gmail.com` |
| **Firebase Auth UID** | `8abpAfBhcFXnPXpVi56WHguST9e2` |
| **Roles** | **`OWNER`** (Account scope) & **`ADMIN`** (Site scope, `ALL_SITES`) |

---

## 1. Can He Replace His Email Safely?

**Yes, he can do it safely**, but **NOT** through the standard web UI alone or by solely updating MongoDB.

In Maintor, authentication is decoupled into two systems:
1. **Firebase Authentication**: Handles credentials, login sessions, tokens, and identity resolution via `authUserId` (`8abpAfBhcFXnPXpVi56WHguST9e2`).
2. **MongoDB / Firestore (`users` collection)**: Stores profile data, preferences, notification flags, and permissions linked via `authUserId`.

Crucially, **the Account ID (`8abpAfBhcFXnPXpVi56WHguST9e2`) matches this user's Firebase Auth UID**, and this user is currently the **sole `OWNER`** of the account.

By **updating the email on the existing Firebase Auth user record** rather than creating a new user, the `authUserId` remains unchanged. This ensures that account ownership, role bindings, site access, and database relations stay **100% intact with zero downtime or permission loss**.

---

## 2. Implications Breakdown

### 2.1 Authentication & Login
- If the email is only changed in MongoDB, Firebase Auth will still expect the old email, preventing login with the new email.
- If updated properly in Firebase Auth (`admin.auth().updateUser(authUserId, { email: newEmail })`), the user's password and authentication token provider remain the same, and they can immediately sign in with the new email.

### 2.2 Account Ownership & Permissions
- The `OWNER` role in the `roles` collection is keyed to `userId: "rQ493m1FRMfUhZI9GXWu"` and `authUserId: "8abpAfBhcFXnPXpVi56WHguST9e2"`.
- Because the `authUserId` and `userId` do not change when updating the email, **ownership is never lost or orphaned**.

### 2.3 Automated Monthly Executive Reports
- The user profile has `monthlyReportEmail: true` (last sent on `2026-11-01`).
- The monthly report job pulls recipient emails directly from the `users` collection.
- Once `users.email` is updated, the next monthly report will automatically route to the new email address.

### 2.4 WhatsApp & Mobile Notifications
- Notifications are enabled (`whatsappNotifications: true`, mobile `+972526986076`).
- WhatsApp notifications are tied to phone number, not email, so they are unaffected unless a phone number change is also desired.

### 2.5 Historical Logs & Past Activity
- **Tickets**: 0 tickets assigned or created by this user.
- **Planned Maintenance**: 0 planned tickets assigned or created.
- **Responsibility Assignments**: 4 team tag assignments have `createdBy: "rQ493m1FRMfUhZI9GXWu"`. Because they reference internal `userId`, they remain completely unaffected.
- **Part Transactions**: 5 stock transactions recorded `user_name: "veridis.environment@gmail.com"` and `user_id: "rQ493m1FRMfUhZI9GXWu"`. These are immutable historical audit snapshots and do not impact ongoing operations.

---

## 3. Step-by-Step Execution Guide

To replace the email address safely from `veridis.environment@gmail.com` to `<new_email>`:

### Option A: Firebase Console + Maintor App UI (Manual)
1. **Firebase Authentication**:
   - Go to [Firebase Console](https://console.firebase.google.com/) > Project `maintor` > **Authentication** > **Users**.
   - Search for `8abpAfBhcFXnPXpVi56WHguST9e2` or `veridis.environment@gmail.com`.
   - Click the three dots > **Change email address** > enter the new email address.
2. **Maintor App / API**:
   - In Maintor App, navigate to **Team / User Profile** and update the email field to match the new email (or update via API `PATCH /v1/accounts/8abpAfBhcFXnPXpVi56WHguST9e2/users/rQ493m1FRMfUhZI9GXWu`).

---

### Option B: Automated Script (Recommended)
Run a script against `maintor-api` using the Firebase Admin SDK / Identity Toolkit and MongoDB to update both records in a single coordinated action:

```javascript
// Example migration logic
const authUserId = '8abpAfBhcFXnPXpVi56WHguST9e2';
const userId = 'rQ493m1FRMfUhZI9GXWu';
const newEmail = 'NEW_EMAIL_HERE@domain.com';

// 1. Update Firebase Auth
await admin.auth().updateUser(authUserId, {
  email: newEmail,
  emailVerified: true
});

// 2. Update MongoDB users collection
await db.collection('users').updateOne(
  { _id: userId },
  { 
    $set: { 
      email: newEmail,
      updatedAt: new Date().toISOString()
    } 
  }
);
```

---

## 4. Verification Checklist
- [ ] User can sign in using `<new_email>`.
- [ ] Account "עברון" loads correctly on the dashboard.
- [ ] Role check confirms `OWNER` status under Account Settings / Team.
- [ ] `monthlyReportEmail` reflects the new email for the next monthly cycle.

