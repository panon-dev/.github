<p align="center"><img src="logo.svg" alt="" width="96"></p>

<h1 align="center">Panon</h1>

<p align="center"><strong>One process today. Many tomorrow. Same code.</strong></p>

Panon is a Go framework for building a modular monolith that can become a distributed system. Each module of your system is a service with a typed contract, and other modules reach it only through that contract. While you build, everything runs as one process. When a module needs machines of its own, you move it out by changing configuration, and the code that calls it stays as it is.

Panon is opinionated, so it decides a few things for you, such as how modules call each other and how calls travel between processes. Where one module ends and the next begins is still your decision.

Everything above is the plumbing. The workflow engine is built on top of it and is the other half of Panon. You describe a record, such as an expense, with its states and the steps between them. Panon creates the database tables and an HTTP route for each step. It also checks who may take each step and records every change. If the workflow engine is too opinionated for your system, you can leave it out and use the rest.

**Start at [panon.dev](https://panon.dev)** for four short lessons and a tutorial.

Panon's plumbing is inspired by [Moleculer](https://moleculer.services). Between processes it uses only NATS, and for now it works only with Postgres. Moleculer was created by [icebob](https://github.com/icebob), and I've admired it for years. Thanks to him and to the team who have worked on it for so long. If you are looking at this repository, I'd recommend reading the [Moleculer documentation](https://moleculer.services/docs/0.15/) first. It explains the ideas that Panon borrows in much more depth.

I'm Jan, and Panon is my first open-source project. I made it for myself, after years of building industrial IoT systems and, mostly, public safety software for governments in Europe. Most of them were distributed systems, and at their core nearly all had the same thing: records that move through states, with rules about who may move them and a log of every change. Panon is what I learned from that. The frameworks behind those systems were good but proprietary, so I built Panon on Moleculer's patterns, which are open and fit that kind of system well. On top of them, Panon adds a workflow engine with permissions, audit and reminders built in, because that is what those systems needed most. It's one person's view, and it won't be the right tool for every system.

*Panon isn't released yet. What the guide describes is built and tested, but APIs may still change.*
