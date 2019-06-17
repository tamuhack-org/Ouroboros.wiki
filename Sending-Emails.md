## In Development (Host and Docker)

For simplicity, Ouroboros uses Django's [console-based email backend](https://docs.djangoproject.com/en/2.2/topics/email/#console-backend) for sending emails in development mode. **When emails are "sent" in development mode, the emails are actually printed out in the terminal running the application.** This reduces the amount of configuration required to set up the application, and also reduces the likelihood of a new developer accidentally revealing their email credentials.

## In Staging/Production
See the [staging/production instructions](different-envs#production).