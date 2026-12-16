<p align="center"><img src="logo.svg" alt="" width="96"></p>

<h1 align="center">Panon</h1>

<p align="center"><strong>Modules today. Services tomorrow. Same code.</strong><br>An opinionated Go framework.</p>

You write your system as modules, one for each area of the business: orders, catalog, invoicing. In Panon each module is a **service** with a typed contract, and modules talk to each other only through those contracts. A service never knows where another one runs, so the same code runs as one process on your laptop or spread across a cluster in production. Which services a process runs is one setting.

Panon makes the choices that are expensive to change later, so you make them once, not under pressure. Where your modules' boundaries go is still up to you.

On top sits a workflow engine for business records: you declare a record's states and steps, and Panon gives you the tables, the HTTP routes, access control and an audit trail.

Panon is inspired by [Moleculer](https://moleculer.services), runs on Postgres and NATS, and signs people in with OIDC.

**Start at [panon.dev](https://panon.dev)**: why Panon exists, four short lessons, and a tutorial.

Panon is in its build phase: everything in the guide is built and tested, nothing is released yet.
