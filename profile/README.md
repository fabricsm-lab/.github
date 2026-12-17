<p align="center"><img src="FabricSM-Lab-Logo.png" alt="FabricSM Lab logo" width="160"></p>

<h1 align="center">FabricSM Lab</h1>

## Our mission

Make Service Management platforms talk to everything around them, simply and safely.

Every integration of ServiceNow or BMC Helix with the systems of a client should be
configured, not coded; it should run inside the network of the client, keep its secrets there,
and never lose a message. We build the framework, the connectors and the templates that make
this possible, once, for every platform.

## What we do

- **Integrations without code**: an interface is a profile in the platform (connector,
  messages, mappings, transformations); creating or changing it needs no new code and no
  deployment.
- **One framework, every platform**: the same model and contract on ServiceNow and on BMC
  Helix, so an integration built for one works the same way on the other.
- **No MID Server**: a single, light component in the client network carries every message,
  outbound and inbound, asynchronous (queued, retried, always closed) and synchronous.
- **Ready-made integrations**: pre-built connectors and message templates instead of starting
  every project from zero.

## Our projects

| Project | What it is |
|---|---|
| [Pontis](https://github.com/fabricsm-lab/Pontis) | The integration engine in the client network, on Apache Karaf and Apache Camel: connectors, queues, transformations, inbound endpoints. Holds the contract shared by every platform |
| [CIF4SNOW](https://github.com/fabricsm-lab/CIF4SNOW) | CIF – Common Integration Framework on ServiceNow: interface profiles, messages, mappings, monitoring workspace |
| [CIF4HELIX](https://github.com/fabricsm-lab/CIF4HELIX) | CIF on BMC Helix (Innovation Studio): the same model and contract, with its own console |
| [SNAP](https://github.com/fabricsm-lab/SNAP) | ServiceNow Autoprovisioning Portal: self-service datacenter infrastructure with FinOps (concept) |
| [SENSE](https://github.com/fabricsm-lab/SENSE) | Sensor Events for ServiceNow: site sensors turned into incidents and field service work orders (concept) |

Connectors available today: HTTP (REST and SOAP), TM Forum Open APIs, GraphQL, OData,
Salesforce, Jenkins, ServiceNow, BMC Helix, JDBC, SFTP, mail, SSH, LDAP, JMS and Kafka.

## Our ambitions

- **Every TM Forum Open API, both ways**: ready-made templates, outbound and inbound, for the
  TMF APIs of our catalog (trouble ticket, orders, inventory, catalog, appointment, and more).
- **Incident bonding between platforms**: ServiceNow to ServiceNow, ServiceNow to Helix, Helix
  to Helix, over TMF621, delivered as a template.
- **The datacenter as a service**: virtual machines on VMware vSphere, Hyper-V, OpenStack, KVM
  and VirtualBox; Kubernetes with Helm; Docker with Compose; Ansible and Terraform;
  PowerShell; with the cost of every resource for FinOps. Offered to the teams as a
  self-service portal in ServiceNow: [SNAP](https://github.com/fabricsm-lab/SNAP).
- **AIOps that helps the platform**: events from Nagios, Zabbix and Netcool deduplicated,
  enriched and correlated for the Event Management of the platform, aware of Change
  Management, with remediation through integration profiles.
- **Sensors on the sites**: MQTT and SNMP alarms (for example air conditioning in telecom
  shelters) turned into incidents or field service work orders before they become outages,
  with the sites and their sensors managed in ServiceNow:
  [SENSE](https://github.com/fabricsm-lab/SENSE).
- **Same experience on ServiceNow and Helix**: the same features, screens and templates on
  both platforms.
- **Quality by default**: every connector tested end to end, demo data with real tests for
  each one, and automated installation tests on a clean node.

## Contributing

### Joining the organization

1. Have a GitHub account with **two-factor authentication** enabled.
2. Ask an owner of the organization for an invitation; accept it from the e-mail or from
   <https://github.com/fabricsm-lab>.
3. You are added to the team of the project you work on and get access to its repository and
   its project board.
4. Set your name and e-mail in Git (`git config --global user.name` / `user.email`) so your
   commits are recognized.
5. Read the `CONTRIBUTING.md` of your project: it tells you how to get a development instance,
   a Pontis backend to work with, and how to build and test.

| Project | Start here |
|---|---|
| Pontis | [README](https://github.com/fabricsm-lab/Pontis#readme) · [INSTALL](https://github.com/fabricsm-lab/Pontis/blob/main/doc/INSTALL.md) |
| CIF4SNOW | [README](https://github.com/fabricsm-lab/CIF4SNOW#readme) · [CONTRIBUTING](https://github.com/fabricsm-lab/CIF4SNOW/blob/main/CONTRIBUTING.md) |
| CIF4HELIX | [README](https://github.com/fabricsm-lab/CIF4HELIX#readme) · [CONTRIBUTING](https://github.com/fabricsm-lab/CIF4HELIX/blob/main/CONTRIBUTING.md) |
| SNAP | [README](https://github.com/fabricsm-lab/SNAP#readme) (concept; contributing rules when the development starts) |
| SENSE | [README](https://github.com/fabricsm-lab/SENSE#readme) (concept; contributing rules when the development starts) |

### How work is planned

- Work is planned as **epics**, split into **features**, split into **stories**, all as
  issues of the repository, linked as sub-issues.
- Keys: `E<n>` for an epic, `F<n>.<m>` for a feature, `S<f>.<n>` for a story.
- Labels: `sprint-<n>`, `lane-<X>` (work that can run in parallel), `area-<name>`.
- A story has three parts: *What to build*, *Acceptance criteria*, *Parallel work*.

### From a story to main

1. Take a story of the current sprint, preferably from your lane; assign it to yourself and
   move it to **In progress**.
2. Ask in the story when something is unclear: never guess on the contract or the data model.
3. Branch from an up-to-date `main`: `feature/<story>-<short-name>` (bug fixes:
   `fix/<issue>-<short-name>`). Never commit directly to `main`.
4. Commit often, with the message `<story> <what changed>`; only files of your story.
5. Open one pull request per story, titled `<story> <title>`, with `Closes #<issue>`; say what
   changed and how you tested it.
6. At least one review before merging; the reviewer checks the acceptance criteria.

### Rules for everyone

- **The contract** between CIF and Pontis (API, logical data model, envelope, templates) lives
  only in Pontis; the CIF projects refer to it and never copy it. A change of the contract is
  proposed in an issue first and agreed with the architect.
- **Language**: code, comments, documentation, commit messages and identifiers are in English.
- **Done** means: acceptance criteria met and tested, build passing, documentation updated,
  test records removed.
- **Security**: never commit secrets, passwords, tokens, keystores or master keys; secret
  values never appear in logs, messages, exports or exceptions; credentials of development
  instances stay on your machine; test data on shared instances is prefixed `[TEST Pontis]`
  and removed at the end.
