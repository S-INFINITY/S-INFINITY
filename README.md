Full-stack developer in London. I build web apps in React and TypeScript, run the servers they live on, and use AI agents to help me look after them.

Most of my product work is React and TypeScript on Appwrite, with S3-compatible storage. At the moment that's a property management platform for UK letting agents, inventory clerks and landlords.

I also run a self-hosted platform that my family and friends use every day: more than 100 containers on Unraid, with GitLab and CI, single sign-on through Authentik, Pangolin and Traefik in front, Prometheus and Grafana for monitoring, and restic backups.

AI agents manage parts of that platform for me. Anything risky needs my approval first, and the commands they run are logged. Smaller jobs go to local models on my own GPU.

## Where the code is

Most of my code lives on my own GitLab server, so the activity graph here only shows part of it. What's public:

- [QMUL-TimeTable-Scraper](https://github.com/S-INFINITY/QMUL-TimeTable-Scraper): turns a Queen Mary University of London timetable into an .ics calendar file. FastAPI and Selenium.
