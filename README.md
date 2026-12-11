# osTicket Helpdesk Lab

A hands-on lab that builds a working IT helpdesk ticketing system with osTicket, then runs it the way an L1 support team would: tickets logged, categorized, prioritized, worked, escalated to L2 and measured against SLAs.

> **Status: work in progress.** Nothing in this repo counts as finished until the matching checklist item below is ticked and has a screenshot in `assets/screenshots/`.

## What this lab covers

- Building a Linux server VM and installing osTicket (Apache, MariaDB, PHP)
- Modeling a support desk: departments, help topics, priorities, SLA plans, agents and roles
- Working 20 realistic tickets through the full lifecycle
- Triggering an SLA breach and an escalation to L2
- Writing a short report from the results

## Progress checklist

- [ ] Server VM created
- [ ] osTicket installed and the setup folder removed
- [ ] Departments, help topics, priorities and SLA plans configured
- [ ] L1 and L2 agent accounts created with different permissions
- [ ] 5 or more knowledge base articles added
- [ ] 20 mock tickets worked to closure
- [ ] One SLA breach demonstrated
- [ ] One L2 escalation demonstrated with a handoff note
- [ ] Report completed with real numbers

## Documents

| Step | Document |
|---|---|
| 1 | [VM and server setup](docs/01-vm-and-server-setup.md) |
| 2 | [Install osTicket](docs/02-install-osticket.md) |
| 3 | [Configure the help desk](docs/03-configuration.md) |
| 4 | [Ticket exercises](docs/04-ticket-exercises.md) |
| 5 | [Report](docs/05-report.md) |
| Reference | [Concepts](docs/concepts.md) |
| Reference | [Handoff note template](templates/handoff-note.md) |
| Reference | [Interview notes](docs/interview-notes.md) |

## Repository layout

```
osticket-helpdesk-lab/
|-- README.md
|-- docs/
|-- templates/
`-- assets/
    `-- screenshots/        one folder per step
```

## Related project

[Troubleshooting Knowledge Base](https://github.com/kunalbhandari1312/Troubleshooting-Knowledge-Base): the articles written there can be loaded into the osTicket knowledge base.

## Lab environment

TODO: add your setup here: host OS, VirtualBox version, Ubuntu Server version, osTicket version and PHP version you installed.

## Author

TODO: your name and LinkedIn profile.
