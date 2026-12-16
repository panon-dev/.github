<p align="center"><img src="logo.svg" alt="" width="96"></p>

<h1 align="center">Panon</h1>

<p align="center"><strong>Modules today. Services tomorrow. Same code.</strong></p>

Panon is a Go framework for building a modular monolith that can become services. You write your system as modules with clear boundaries: each one a service with a typed contract, reached only through it. Run them as one process while you build; when a module needs machines of its own, move it out by configuration, without touching the code that calls it.

Panon makes the choices that are expensive to change later, so you make them once, not under pressure. Where your modules' boundaries go is still up to you.

On top sits a workflow engine for the records your business runs on. You describe their states and steps as data, and Panon adds the database tables, an HTTP route for every step, roles and permissions, an audit trail, and tracing of every call.

Panon is inspired by [Moleculer](https://moleculer.services), runs on Postgres and NATS, and is in its build phase: everything in the guide is built and tested, nothing is released yet.

**Start at [panon.dev](https://panon.dev)**: why Panon exists, four short lessons, and a tutorial.
