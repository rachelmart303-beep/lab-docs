---
title: Introduction
description: Core concepts of the example SDK
---

# Introduction

The SDK exposes a small client with three methods: `list`, `get` and `create`.

## Authentication

Pass an API key through the `Authorization` header:

```http
Authorization: Bearer <YOUR_API_KEY>
```

## Errors

The client raises `LabError` with a `code` and a `message`. Retry with exponential backoff.

| Code | Meaning |
| --- | --- |
| not_found | The note does not exist |
| rate_limited | Too many requests |
