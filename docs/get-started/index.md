---
sidebar_position: 0
title: Introduction
description: What is Frank!Framework and how to get started building integrations.
---

# Introduction

Frank!Framework is an open-source, low-code integration framework for building message-based adapters and connecting systems. It uses XML configuration to
define pipelines that receive, transform, and route messages — without writing application code.

## How It Works

You define your integrations in XML configuration files. The framework loads these at startup and exposes each adapter as a running service. An adapter combines
a receiver (input) with a pipeline of pipes (processing), and can use senders to reach other systems.

See [Core Concepts](core-concepts.md) for the building blocks and a complete Hello World example.

## Choose Your Setup

Get Frank!Framework running in minutes using one of these approaches:

- **[Docker](docker/running-with-docker-compose.md)** — Run a pre-built image with Docker Compose. Recommended for most users.
- **[Java (from source)](java/building.md)** — Build and run from source using Maven. For contributors or advanced customization.

## What's Next

Once you have the framework running, read [Core Concepts](core-concepts.md) to learn the building blocks of an adapter.
