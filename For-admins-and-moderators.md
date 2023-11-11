# Support

The support system in Leornian is currently just a provisional, hastily-built messaging system, designed so that communication records can be kept in the same site and database for simplicity's sake (i.e. skips having to set up and operationally integrate, say, a third-party help desk system, or even a support email address).

All users with `is_staff` (or `is_superuser`) status can use the support module (read all support messages, send messages).

When sending messages, note that:
- The subject line is used as-is in the email to be sent. If this message is in reply to a user-initiated communication, then prefixing the user's subject line with "Re:" is the best practice.
- The system displays the "from" identification of messages sent using the admin/moderator interface (the "Send Support Message" form, not the user-facing "Contact Support" form), but this is for internal tracking only; the email sent does not include details on the exact Leornian admin/moderator account used to send the message.

# Moderation

The content moderation system in Leornian (termed "Content & Account Reports" in the UI) is currently just a ticketing system, mostly. Actual moderation actions, other than sending message responses, are to be performed using the Django admin.

All users with `is_staff` status can view all reports and send message responses to the tickets.

Possible content (note) moderation actions:
- Set and lock visibility to "Unlisted" (prevents note author from setting the note back to "Normal" visibility): this can be performed using the Django admin by any user with `is_staff` status.
- Delete note: requires specific Django admin permission (or user with `is_superuser` status); use this only as a last resort, as this will also delete the content in other users' collections!

Possible account moderation actions:
- Deactivate account: this prevents the user from logging in; performed using the Django admin, by unchecking the "Active" flag on the user's account; needs appropriate Django admin permissions in addition to `is_staff`.
- Delete account: use only as a last resort; requires appropriate Django admin permissions in addition to `is_staff`.

As messages/notifications in content & account reports are only between the reporter and site admins/mods, the reported user should be notified of any moderation actions separately; use the Support module for this. This is particularly necessary in cases like account deactivation: as the affected user cannot log in, the user can only fall back on the anonymous support form to appeal the moderation action.

# Registration

The account sign-up form is already protected by hCaptcha, but if ever there is a spam event and this protection proves insufficient, sign-ups can be closed by setting `LEOR_REG_OPEN=False` in the Django configuration and restarting the application.