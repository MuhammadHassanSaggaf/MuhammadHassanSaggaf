# Muhammad Hassan Saggaf

Founder of **[Shunli Solutions](https://shunlisolutions.com)** — managed ERPNext for Kenyan SMEs. We set up and run the system — accounting, inventory, POS — with KRA eTIMS invoicing and M-Pesa payments built in. Invoices are signed and transmitted to KRA's eTIMS from inside the system, M-Pesa payments post against the right invoice, and you don't hire an IT team to make it happen. You run your business; we run your technology.

## What I've built

- **KRA eTIMS (OSCU) integration for ERPNext** — a Frappe app I built that connects a business's own ERPNext straight to KRA's eTIMS, with no third-party service in between holding its tax data. Passed all 23 test cases in KRA's GavaConnect conformance suite. Closed source; walkthrough on a scheduled call, booked through the site.
- **Managed ERPNext hosting** — each business runs on its own database and subdomain, set up the same proven way every time, so the same checks are done for every client and nothing is left to memory. Off-site backups every six hours, held with a separate provider, with a documented restore and rollback procedure.
- **M-Pesa payments** — paid from the invoice or the POS till, posted back against the originating invoice.
- **Custom Frappe apps on top of ERPNext** — when a business's way of working falls outside what ERPNext does out of the box, I build the missing piece. One such app is finished; two more are in development.

## How it's run

Servers are hosted in Europe, behind a content-delivery network and web application firewall. Client systems are isolated from one another, and the environment is rebuilt from a written, version-controlled definition rather than by hand, so recovery is a repeatable procedure. Application versions are pinned to exact commits; a client's system does not change underneath the client without a release, no release ships without review and explicit sign-off, and every one can be rolled back. Every production change is backed up first and checked afterwards. Provider, stack and architecture details are shared on a call, not on a public page.

Shunli Solutions Ltd is a registered Kenyan private company.

## How I work

I'm Shunli's architect and its engineer: I design the systems, build the integrations, and run the hosting. Plans are written down before work starts. When something breaks in production, the fix ships with a written rule, kept in the repo next to the code, so the same failure doesn't come back. The aim is work good enough that the next client comes by referral.

## Background

Trained at Moringa School before starting Shunli. Public repos here are learning projects and upstream forks I've evaluated; Shunli's production code is private.

## Contact

Contact form at [shunlisolutions.com/contact/](https://shunlisolutions.com/contact/) · [LinkedIn](https://www.linkedin.com/in/muhammad-saggaf-736259303/)

The service is delivered remotely — anywhere in Kenya, and available to businesses across East Africa.
