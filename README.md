# Job Search

Mike's personal job search app. Static site on Netlify, data in Supabase (tables `jobs` and `job_config`, row level security limited to his account).

Claude adds and scores jobs from Indeed on a weekday schedule and works the apply queue on request, through the Supabase connector.
