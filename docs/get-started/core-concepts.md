---
sidebar_position: 1
title: Core Concepts
description: The building blocks of a Frank!Framework application - adapters, receivers, pipelines, pipes, senders and messages.
---

# Core Concepts

A Frank!Application contains one or more **configurations**, and each configuration contains one or more **adapters**. An adapter is one integration task: for
example, "receive an order, process it, and return a result".

:::tip[In short]
A **listener** receives a message, a **pipeline** of **pipes** processes it, and a **sender** can pass it to another system. Everything below expands on these
four ideas.
:::

## A first example

Start with something concrete. This adapter answers an HTTP request with "Hello World":

```xml
<Configuration>
    <Adapter name="HelloWorld">
        <Receiver name="HelloWorldReceiver">
            <ApiListener name="HelloWorldListener"
                         uriPattern="hello-world"
                         allowAllParams="false"/>
        </Receiver>

        <Pipeline firstPipe="greet">
            <Exits>
                <Exit name="done" state="SUCCESS"/>
            </Exits>

            <EchoPipe name="greet" getInputFromFixedValue="Hello World">
                <Forward name="success" path="done"/>
            </EchoPipe>
        </Pipeline>
    </Adapter>
</Configuration>
```

1. The [`ApiListener`](https://reference.frankframework.org/#/Components/Listeners/ApiListener) receives a request on `hello-world`, via the receiver.
2. The adapter starts its pipeline at the pipe named `greet`.
3. The [`EchoPipe`](https://reference.frankframework.org/#/Components/Pipes/EchoPipe) uses the fixed value `Hello World` instead of the incoming message.
4. On `success`, the forward leads to the `done` exit. The result is returned as the HTTP response.

This is adapted from the
framework's [Hello Beautiful World example](https://github.com/frankframework/frankframework/blob/69e388b9bef1b42b9313b7701883cc214950537a/example/src/main/resources/ConfigurationHelloBeautifulWorld.xml).
To run it yourself, first [set up the framework](index.md#choose-your-setup) and see [XML Configuration Basics](../manual/configuration/xml/basics.md) for where
configuration files go.

## The big picture

```text
Incoming system
    |
    v
Adapter
    Receiver
      Listener -- receives the incoming message
    Pipeline
      Pipe --> Pipe --> ... --> Exit
                 |
                 +--> Sender --> destination (optional)
    |
    +--> response or other handling of the result
```

This is a mental model, not the only possible flow: an adapter may have multiple receivers, a pipeline may branch, and not every pipeline needs a sender.

## Concepts at a glance

| Concept                                       | What it does                                          |
|-----------------------------------------------|-------------------------------------------------------|
| [Adapter](#adapter)                           | One integration task; groups receivers and a pipeline |
| [Listener / Receiver](#listener-and-receiver) | Receives a message from the outside                   |
| [Pipeline](#pipeline)                         | Runs pipes in order and defines how processing ends   |
| [Pipe](#pipe)                                 | One processing step                                   |
| [Sender](#sender)                             | Sends a message to a destination                      |
| [Message](#message)                           | The data being processed                              |

## Adapter

An **adapter** brings the pieces of an integration together. It manages its receivers and pipeline and collects processing statistics.

An adapter can have several receivers if the same processing should be reachable through different channels. Each receiver handles the result for its own
channel. For example, an order-handling adapter could receive orders both over HTTP and from a queue, and run both through the same pipeline.
See [Adapter Status](../manual/operations/adapter-status.md) for how adapters appear when running.

## Listener and receiver

A **listener** connects an adapter to an incoming channel. For example, an `ApiListener` receives HTTP requests; other listener types work with other sources
such as queues or files. The listener extracts the message from the received data and may add information to the processing context.

A listener sits inside a **receiver**. The receiver connects the listener to the adapter and manages concerns such as message storage and processing status
(see [Message Management](../manual/operations/message-management.md)). For a request-response listener, the result is returned to the caller. An asynchronous
receiver can instead use a sender for a successful result and an error sender for an error result.

Listeners differ in how messages arrive:

- **Pulling** listeners poll a channel for messages.
- **Pushing** listeners are message-driven: incoming messages are pushed to the handler.

Pulling versus pushing describes *how a message arrives*; synchronous versus asynchronous describes whether a response is expected. These are separate
distinctions.

Browse all listeners in the [Frank!Doc reference](https://reference.frankframework.org/#/Components/Listeners).

## Pipeline

The **pipeline** processes incoming messages. It contains pipes and defines the possible exits, which describe how processing ends.

Pipes normally run in their configured order, but **forwards** can direct execution to another pipe or to an exit. A forward's `name` identifies an outcome of a
pipe; its `path` names the next pipe or exit. For example, a validation pipe can route `success` and `failure` to different steps.

For example, a pipeline could validate an order, transform it with XSLT, and send it to a backend, ending in a `SUCCESS` exit when all steps work and in an
`ERROR` exit when validation fails.

An exit has a name and a state, such as `SUCCESS` or `ERROR`, and can specify a response code. If no exits are configured, the framework creates a `READY` exit
with state `SUCCESS`. `REJECTED` is a separate state for messages not accepted for pipeline processing.

More on
this: [Exits and Global Forwards](../manual/configuration/xml/exits-and-global-forwards.md), [Pipeline Parts](../manual/configuration/xml/pipeline-part.md)
and [Validators](../manual/configuration/xml/validators.md).

## Pipe

A **pipe** is one action in a pipeline. Depending on its type, it might validate, transform, route, or send a message. A pipe works with an input message and
the pipeline session, and produces a result that determines the message and the next step.

For example, an `EchoPipe` can produce a fixed response, while a [`SenderPipe`](https://reference.frankframework.org/#/Components/Pipes/SenderPipe) delegates
sending to a sender. Give pipes meaningful names: forwards use those names to identify their targets.

The **pipeline session** is a collection of named values available during processing, separate from the current message. For example, a pipe can store its
result with `storeResultInSessionKey`, and another can read it with `getInputFromSessionKey`.

Browse all pipes in the [Frank!Doc reference](https://reference.frankframework.org/#/Components/Pipes).

## Sender

A **sender** sends a message to a configured destination. In a pipeline, a `SenderPipe` contains a sender and optionally receives its reply. A receiver can also
use senders to deliver results of asynchronous processing.

For example, an [`HttpSender`](https://reference.frankframework.org/#/Components/Senders/HttpSender) calls a REST service, and a `SenderPipe` containing it
passes that service's response on to the next pipe.

With a synchronous sender, the result is the reply to the request. With an asynchronous sender, the result is a message ID rather than a reply. The exact
behavior depends on the sender and its configuration.

Browse all senders in the [Frank!Doc reference](https://reference.frankframework.org/#/Components/Senders). For common combinations,
see [Integration Patterns](../manual/configuration/integration-patterns.md).

## Message

A **message** is the data being received, passed between pipes, or sent onward. It might be an HTTP request body, XML, JSON, or binary data; it is not limited
to one format. For example, an order might arrive as a JSON body, be transformed into XML by a pipe, and be sent onward as XML.

Internally, the framework's `Message` wraps the data and offers access as text, bytes, readers, and streams. It can buffer data in memory or on disk depending
on size and configuration (see [Large Messages](../manual/configuration/large-messages.md)). Message context holds metadata such as character encoding; the
pipeline session holds separately named processing values.

## Where to go next

Continue with [Further Reading](further-reading.md) for configuration guides, deployment options, testing tools, and more.