# MediGo Wiki

MediGo is a web application for managing medical appointments. It provides separate workspaces for patients, doctors, and administrators, with access controlled by role and resource ownership.

The application is server-rendered with Express and Pug. The interface and user-facing messages are currently in Spanish; this wiki is an English guide to the project.

## What MediGo supports

- Patient accounts, email verification, sign-in, password recovery, and profile management.
- Appointment booking, appointment history, cancellation, and rescheduling.
- Doctor invitations, schedules, assigned appointments, patient lists, and consultations.
- Administrative management of patients, doctors, specialties, schedules, exceptions, and appointments.
- Email notifications and a Meta WhatsApp Cloud API integration for linked patient accounts.

Features are implemented in increments. See the current source under [`src/modules`](../../../src/modules) and the [routes overview](Routes-and-API.md) for the behavior available in this checkout.

## Wiki pages

- [Getting Started](Getting-Started.md): install, configure, migrate, and run MediGo locally.
- [User Guide](User-Guide.md): account flows and tasks for each role.
- [Architecture and Data](Architecture-and-Data.md): modules, request flow, and database model.
- [Routes and API](Routes-and-API.md): implemented web routes and the WhatsApp webhook.
- [Configuration and Integrations](Configuration-and-Integrations.md): environment variables, email, WhatsApp, and deployment notes.
- [Security and Privacy](Security-and-Privacy.md): authorization, sessions, tokens, and handling of medical data.
- [Testing and Contributing](Testing-and-Contributing.md): tests, CI, and the project’s contribution workflow.
- [Troubleshooting](Troubleshooting.md): common local setup issues.

## Project conventions

- Product name: **MediGo**.
- Technical identifiers and source code are in English; the user interface is in Spanish.
- MySQL stores application data through Sequelize migrations.
- Project work is tracked in GitHub issues and pull requests targeting `develop`.

