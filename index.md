---
title: Home
description: Lab Notes documentation home
---

# Lab Notes

Welcome to the Lab Notes documentation. This site explains how to install, configure and use the
example SDK, with quick starts, API reference pages and troubleshooting guides.

## Getting started

- Read the [Introduction](/introduction) to learn the core concepts.
- Copy the code examples below into your project.

```bash
npm install @lab/notes-sdk
```

```js
import { createClient } from "@lab/notes-sdk";

const client = createClient({ region: "us-east-1" });
const notes = await client.list({ limit: 10 });
console.log(notes);
```
