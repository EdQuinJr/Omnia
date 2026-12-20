# Omnia

**Omnia is a ServiceNow application framework for coordinating retail operations across stores.** It brings store inquiries, customer complaints, facility maintenance, and multi-store work into a shared operational model, informed by Customer Service Management (CSM) practices.

## What it supports

- Tracking retail cases and their related work items
- Associating operational work with store locations
- Coordinating templated case execution across multiple stores
- Capturing retail context such as category, customer impact, and store details

## Repository contents

This repository contains a ServiceNow application export: generated XML records, application metadata, and a checksum. The application files live in the application-ID directory at the repository root. They are intended to be managed through ServiceNow Source Control, not edited as ordinary source files.

## Install or import

Before importing the application, make sure its dependencies are available in your ServiceNow instance:

- Customer Service
- System Import Sets
- System (`apps/system_user`)

Then use your instance's ServiceNow Source Control workflow to import the application from this repository. Resolve and activate dependencies before installing the application; the repository does not manage those dependencies for you.

## Contributing and source control

Make application changes in a ServiceNow instance and use ServiceNow Source Control to commit and push them. Avoid editing generated export files or mixing unrelated revisions into the application snapshot; changes made outside ServiceNow can cause checksum or import problems. The application directory's [README](4ccdd3a0833732105d6894b6feaad302/README.md) includes recovery guidance for source-control inconsistencies.

## License

See [LICENSE](LICENSE) for license details.