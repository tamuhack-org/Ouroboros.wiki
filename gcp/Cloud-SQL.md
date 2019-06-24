# How is this used?
In development, the Django application stores hacker data locally in a SQLite table. In production, a local database isn't usually good enough. There are two approaches that people usually take to have a database in production:
- Self-host your own database. This gives you complete control over how your database behaves.
- Use a managed database provided as a service. We chose to do this, because it reduces the need for you to configure your database, basically (knock on wood) guarantees that your DB won't crash, and is usually easier to hand off from year to year.


# Setting up Cloud SQL for Ouroboros
1. Go ahead and navigate to [Cloud SQL](https://console.cloud.google.com/sql/instances) in the GCP Cloud Console (the previous link will take you there directly, just select your project).
2. Create a new instance.
3. Choose the PostgreSQL engine. (This choice is perfectly arbitrary, but our production settings are configured to use PostgreSQL).
4. Pick an instance ID. (I've chosen `ouroboros`)
5. You can choose whether to generate or manually create a password. **Note that if you generate it, you won't be able to see it again, so copy it down!**
6. Pick a location that best suits you. Because TAMUhack is closer to `us-central` than `us-east` or `us-west`, I picked `us-central`. The zone is for even more fine-tuning, but I left it as the default.
7. Use whatever PostgreSQL version you want. Since this is a really important application, I chose to use the latest version that wasn't labeled as beta.
8. Create the instance.

To create a database, our instance needs to be fully constructed, so wait for that to happen. 

9. Go to the `DATABASES` tab of your newly-created instance, and name your database. The name of the database **MUST** be the same as the name of the database listed in the Django settings file. For us, that means the database was named `ouroboros`.