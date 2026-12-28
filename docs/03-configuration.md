# Step 3: Configure the help desk

Everything here is done in the staff panel under **Admin Panel**. Menu names can differ slightly between osTicket versions, so use the search or menu that matches yours.

## Departments

| Department | Purpose |
|---|---|
| L1 Support | Receives all new tickets |
| L2 Support | Handles escalated issues |
| Network | Network and connectivity issues |

   ![Departments list ](../assets/screenshots/03-configuration/01-departments-list.png)

## Help topics

Create a help topic for each category so tickets are categorized when they are created.

| Help topic | Typical issues |
|---|---|
| Password and Access | Password resets, account locks, permissions |
| Hardware | Laptops, monitors, printers, peripherals |
| Software | Application errors, installs, updates |
| Network and VPN | Wi-Fi, VPN, no internet |
| Email | Outlook, mailbox, attachments |
| Service Request | New account, new software, access requests |

  ![Help topics list ](../assets/screenshots/03-configuration/02-help-topics-list.png)
  ![Help topics edit list ](../assets/screenshots/03-configuration/03-help-topic-edit.png) 

Route each topic to L1 Support by default.

## Priorities and SLA plans

osTicket ships with the priorities Low, Normal, High and Emergency. Create an SLA plan for each. The values below are examples for the lab. Real organizations set their own.

| Priority | Example SLA (grace period) | Example use |
|---|---|---|
| Emergency | 1 hour | Many users down or a critical service is unavailable |
| High | 4 hours | One user cannot work at all |
| Normal | 24 hours | Issue with a workaround available |
| Low | 48 hours | Question or minor request |

  ![SLA plans list ](../assets/screenshots/03-configuration/04-sla-plans-list.png) 

Tickets that pass their SLA time are flagged as overdue, which is what the breach exercise uses.

## Agents and roles

1. Create two roles: one for L1 agents with limited permissions (no deleting tickets) and one for L2 agents with broader permissions.
  ![Agent roles list ](../assets/screenshots/03-configuration/05-roles-list.png) 

2. Create one agent account for each, in the matching department.
  ![Agent role permissions list ](../assets/screenshots/03-configuration/06-role-l1-permissions.png) 
  ![Agent role permissions list ](../assets/screenshots/03-configuration/07-role-l2-permissions.png) 

## Knowledge base and canned responses

- Add at least 5 knowledge base (FAQ) articles. The articles from the [Troubleshooting Knowledge Base](https://github.com/kunalbhandari1312/Troubleshooting-Knowledge-Base) project work well here.

  ![FAQ form lists ](../assets/screenshots/03-configuration/08-kb-faq-add-form.png) 
  ![FAQ article form lists ](../assets/screenshots/03-configuration/09-kb-faq-list.png) 

- Add canned responses for common replies such as acknowledging a ticket and asking for more information.

## Knowledge base on the customer portal

The knowledge base is also visible to end users on the customer portal, so they can look for a fix before they open a ticket and are grouped into categories (

|---|---|
| Password and Access | Password resets, account locks, permissions |
| Hardware | Laptops, monitors, printers, peripherals |
| Software | Application errors, installs, updates |
| Network and VPN | Wi-Fi, VPN, no internet |
| Email | Outlook, mailbox, attachments |).

  ![Knowledge base page on the customer portal](../assets/screenshots/03-configuration/10-kb-portal-view.png)

## Routing and escalation

- Use ticket filters to route tickets by help topic or keyword where it helps.
- L1 agents use the **Transfer** action to move a ticket to L2 and add an internal note using the [handoff note template](../templates/handoff-note.md).

## Evidence to capture

- Departments, help topics and SLA plans pages
- The role permission settings for L1
- The knowledge base list

Save screenshots in `assets/screenshots/03-configuration/`.
