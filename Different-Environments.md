# Development
# Staging
# Production

Production is a bit complicated. There's a massive switch from local infrastructure to cloud-based infrastructure, and it's a bit to wrap your head around, so we'll go into it here:

## Database ([Google Cloud SQL](https://cloud.google.com/sql/docs/))
Instead of running locally, Django connects to Google Cloud SQL.

## Resumes ([Google Cloud Storage](https://cloud.google.com/storage/))
Resumes that are uploaded by hackers that would ordinarily be stored locally are now stored in a Google Cloud Storage bucket. This is accomplished by creating a GCP Service Account.

## Email ([SendGrid](https://app.sendgrid.com/))
Emails are sent using SendGrid.