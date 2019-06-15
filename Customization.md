Ouroboros was designed with customization in mind. We've tried our best to make it as easy as possible to quickly and effectively swap out settings, strings, and styling with minimal intervention. There are a few places where unfortunately, we couldn't make that happen, but we'll highlight those and how to customize those tricky bits to make your life easier.

## Strings and Settings
The most fundamental changes that you'll need to make to suit the application to your own needs include:

- Changing the event name from Howdy Hack to your event name
- When your event starts and ends
- Changing how long you'd like to give hackers to RSVP (in days)

These (and other) settings can be found in [`ouroboros/ouroboros/settings/customization.py`](https://github.com/aggie-coding-club/Ouroboros/blob/master/ouroboros/ouroboros/settings/customization.py). These settings are globally available to the Django application, and are used in templates and emails.

## Emails (TRICKY)

### Hard-Coded Strings
There are a few emails that Ouroboros defers to Django to handle. Rather than re-invent the wheel, we deferred to Django to handle the password reset process. However, because Django doesn't provide context to emails by default, we hard-coded the name of our event in `password_reset_email.html` twice. You can just change the HTML  here, and the email will be fixed.

### Styling

## Templates