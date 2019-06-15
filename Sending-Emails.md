## In Development (Host and Docker)

For simplicity, Ouroboros uses Django's [console-based email backend](https://docs.djangoproject.com/en/2.2/topics/email/#console-backend) for sending emails in development mode. **When emails are "sent" in development mode, the emails are actually printed out in the terminal running the application.** This reduces the amount of configuration required to set up the application, and also reduces the likelihood of a new developer accidentally revealing their email credentials.

## In Staging/Production

**Prerequisite**: Set up a [production configuration](prod-config)

To send actual emails through Ouroboros, the steps are pretty simple.

1. Create a file called `SECRET_EMAIL_CONFIG.json` in your production `config` directory. Copy the template below into the newly-created file, substituting values for your email provider, username, password, and SMTP port as necessary. If you need to configure options aside from the ones provided in the template, please look at [`ouroboros/ouroboros/settings/prod.py`](https://github.com/aggie-coding-club/Ouroboros/blob/367e8def62f81747152eea4c3874c5c181f0a09b/ouroboros/ouroboros/settings/prod.py#L38), and see [Django's email documentation](https://docs.djangoproject.com/en/2.2/topics/email/#smtp-backend) for further details.
```
{
    "EMAIL_HOST": "smtp.gmail.com",
    "EMAIL_HOST_USER": "enter your email address here", 
    "EMAIL_HOST_PASSWORD": "enter your email password here", 
    "EMAIL_PORT": 587
}
```

2. Save the file and close it.
3. Run Ouroboros using Docker in production mode. If you're encountering errors running in prod mode, please ensure that you've followed the [production configuration](prod-config) steps. 

You might be having database conflicts, in which case you should completely delete your development database by doing `docker system prune -af --volumes`.

If you need to configure

Instead of printing to the command line, assuming you've set up your email configuration correctly, the destination email address should receive actual emails!