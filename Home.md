# UJLP Website Handbook

Documentation for maintaining the Undergraduate Journal of Law and Politics website at the University of Virginia.

[Visit the website](https://ujlawandpolitics.org) · [Source repository](https://github.com/RobBundy2002/UJLP) · [Actions and deployment status](https://github.com/RobBundy2002/UJLP/actions)

## Find the right guide

| I want to… | Guide |
| --- | --- |
| Run the website on my computer | [Getting Started](Getting-Started) |
| Understand how the site is organized | [Architecture](Architecture) |
| Add an issue, article, or staff headshot | [Content and Staff](Content-and-Staff) |
| Upload meeting materials or review affiliations | [Admin Handbook](Admin-Handbook) |
| Configure the database and permissions | [Supabase Setup](Supabase-Setup) |
| Deploy a change or check a failed release | [Deployment](Deployment) |
| Understand the automated repository checks | [Automation and Maintenance](Automation-and-Maintenance) |
| Fix a common error | [Troubleshooting](Troubleshooting) |

## Architecture diagrams

Start with the [system and frontend diagrams](Architecture), then explore [database relationships](Data-Architecture), [authentication and upload flows](Authentication-and-Workflows), and [deployment and automation](Delivery-Architecture). These are implementation diagrams, with source references and current limitations.

## What the site includes

Journal issues, PDF downloads, online article readers, research areas, staff profiles, announcements, meeting recaps, and the UJLP Network member portal backed by Supabase, plus a digital book reader and personal bookshelf.

Public meeting recaps live inside **Announcements**. Administrators upload slides, recordings, and other approved materials through the site. Member profile data and affiliation reviews use database permissions rather than relying on hidden buttons.

## Where documentation lives

This Wiki is the browsable handbook. The main repository contains the versioned implementation details and migration files:

- [README](https://github.com/RobBundy2002/UJLP/blob/main/README.md)
- [Generated commands, configuration names, and routes](https://github.com/RobBundy2002/UJLP/blob/main/docs/REPOSITORY_REFERENCE.md)
- [Community features and database rollout](https://github.com/RobBundy2002/UJLP/blob/main/docs/community-features.md)
- [Automation reference](https://github.com/RobBundy2002/UJLP/blob/main/docs/REPOSITORY_AUTOMATION.md)
- [Visual site history](https://github.com/RobBundy2002/UJLP/blob/main/docs/HISTORY_CHANGELOG.md)

If a command or workflow changes, check the repository source and update the relevant Wiki page. This Wiki is maintained separately; it is not automatically synchronized with the README.
