# Architecture overview - Model Context Protocol

## Scope

The Model Context Protocol includes the following projects:

* MCP Specification: A specification of MCP that outlines the implementation requirements for clients and servers.
* MCP SDKs: SDKs for different programming languages that implement MCP.
* MCP Development Tools: Tools for developing MCP servers and clients, including the MCP Inspector
* MCP Reference Server Implementations: Reference implementations of MCP servers.

MCP focuses solely on the protocol for context exchange—it does not dictate how AI applications use LLMs or manage the provided context.

## Concepts of MCP

### Participants

MCP follows a client-server architecture with these key participants:

* MCP Host: The AI application that coordinates and manages one or multiple MCP clients
* MCP Client: A component that maintains a connection to an MCP server and obtains context from an MCP server for the MCP host to use
* MCP Server: A program that provides context to MCP clients

### Layers

MCP consists of two layers:

* Data layer: Defines the JSON-RPC based protocol for client-server communication, including lifecycle management, and core primitives.
* Transport layer: Defines the communication mechanisms and channels that enable data exchange between clients and servers.

#### Data layer

The data layer implements a JSON-RPC 2.0 based exchange protocol that defines the message structure and semantics, including:

* Lifecycle management: Handles connection initialization, capability negotiation, and connection termination
* Server features: Tools, resources, and prompts from an MCP server
* Client features: Sampling, elicitation, and logging
* Utility features: Notifications and progress tracking

#### Transport layer

The transport layer manages communication channels and authentication, supporting two transport mechanisms:

* Stdio transport: Uses standard input/output streams for local processes
* Streamable HTTP transport: Uses HTTP POST with optional Server-Sent Events for streaming capabilities

### Data Layer Protocol

MCP uses JSON-RPC 2.0 as its underlying RPC protocol, with lifecycle management to negotiate capabilities and protocols.

#### Primitives

MCP defines three core server primitives:

* Tools: Executable functions that AI applications can invoke to perform actions
* Resources: Data sources that provide contextual information to AI applications
* Prompts: Reusable templates that help structure interactions with language models

MCP also defines client primitives:

* Sampling: Allows servers to request language model completions from the client's AI application
* Elicitation: Allows servers to request additional information from users
* Logging: Enables servers to send log messages to clients for debugging and monitoring

#### Notifications

The protocol supports real-time notifications to enable dynamic updates between servers and clients, sent as JSON-RPC 2.0 notification messages.

## Example

### Data Layer

A step-by-step walkthrough of an MCP client-server interaction includes:

1. Initialization (Lifecycle Management): Client-server capability negotiation handshake
2. Tool Discovery: Client requests available tools from the server
3. Tool Execution: Client executes discovered tools
4. Real-time Updates: Server proactively notifies clients about changes in available tools