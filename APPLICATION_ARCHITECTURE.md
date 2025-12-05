# Application Architecture Guide

## Overview

This application is a **Spring Boot-based MCP Client with an integrated command-line chatbot interface**. It is NOT a full-stack application with a separate UI - instead, it combines multiple roles into a single Spring Boot application.

## What This Application IS

This is a **unified Spring Boot application** that serves as:

1. **MCP Client** - Connects to external MCP servers (Brave Search)
2. **AI Chat Client** - Integrates with Anthropic's Claude AI model
3. **Command-Line UI** - Provides an interactive terminal-based chatbot interface
4. **Orchestrator** - Coordinates between the AI model and MCP tools

## Architecture Components

```
┌─────────────────────────────────────────────────────────────┐
│           Spring Boot Application (brave-chatbot)           │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │         Command-Line Interface (Scanner)            │   │
│  │              (Terminal Chatbot UI)                  │   │
│  └────────────────────┬────────────────────────────────┘   │
│                       │                                      │
│                       ▼                                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │          Spring AI ChatClient                       │   │
│  │         (Conversation Manager)                      │   │
│  │  • MessageChatMemoryAdvisor (conversation history) │   │
│  │  • SyncMcpToolCallbackProvider (tool integration)  │   │
│  └─────────┬──────────────────────────┬────────────────┘   │
│            │                          │                      │
│            ▼                          ▼                      │
│  ┌──────────────────┐      ┌─────────────────────────┐    │
│  │ Anthropic Claude │      │   McpSyncClient         │    │
│  │   AI Model       │      │  (MCP Client Library)   │    │
│  │  (via API)       │      │                         │    │
│  └──────────────────┘      └───────────┬─────────────┘    │
│                                         │                    │
└─────────────────────────────────────────┼────────────────────┘
                                          │
                                          │ stdio
                                          │
                            ┌─────────────▼───────────────┐
                            │  Brave Search MCP Server    │
                            │  (External Process)         │
                            │  Node.js executable         │
                            └─────────────────────────────┘
```

## Component Breakdown

### 1. Command-Line Interface (UI Layer)

- **Location**: `Application.java` - `CommandLineRunner` bean
- **Purpose**: Provides the user-facing chatbot interface
- **Technology**: Java Scanner for terminal input/output
- **Functionality**:
  - Displays prompts to the user
  - Captures user input
  - Shows AI responses
  - Runs in a continuous loop until terminated

### 2. Spring AI ChatClient (Application Core)

- **Location**: `Application.java` - `ChatClient.Builder` configuration
- **Purpose**: Manages conversation flow and AI interactions
- **Key Features**:
  - **System Prompt**: Defines the assistant's personality and capabilities
  - **Tool Callbacks**: Enables the AI to call external tools (MCP)
  - **Memory Advisor**: Maintains conversation history for context
- **Configuration**:
  ```java
  chatClientBuilder
    .defaultSystem("You are useful assistant...")
    .defaultToolCallbacks(new SyncMcpToolCallbackProvider(mcpSyncClients))
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(...).build())
    .build()
  ```

### 3. MCP Client (Integration Layer)

- **Location**: Auto-configured by Spring AI MCP starter
- **Purpose**: Connects to external MCP servers and exposes their tools
- **Configuration**: `application.properties` + `mcp-servers-config.json`
- **How it Works**:
  1. Spring Boot starts and reads MCP configuration
  2. Launches external MCP server process (Brave Search)
  3. Establishes stdio communication channel
  4. Discovers available tools from the MCP server
  5. Exposes tools to the ChatClient via `SyncMcpToolCallbackProvider`

### 4. Brave Search MCP Server (External Service)

- **Location**: External Node.js process
- **Purpose**: Provides web search capabilities via Brave API
- **Communication**: Standard input/output (stdio) with the MCP client
- **Launch**: Automatically started by the MCP client
- **Tools Provided**: Web search functionality

### 5. Anthropic Claude (AI Model)

- **Location**: External API service
- **Purpose**: Natural language understanding and generation
- **Integration**: Spring AI Anthropic starter
- **API Key**: Required via `ANTHROPIC_API_KEY` environment variable

## Data Flow

### User Query Flow

```
1. User types question in terminal
   ↓
2. Scanner captures input
   ↓
3. ChatClient receives prompt
   ↓
4. Claude AI processes the request
   ↓
5. If web search needed:
   a. Claude requests tool call
   b. MCP Client forwards to Brave Search server
   c. Brave Search server queries Brave API
   d. Results return through MCP Client
   e. Claude processes results
   ↓
6. Claude generates response
   ↓
7. Response displayed in terminal
   ↓
8. Conversation added to memory
   ↓
9. Loop continues (back to step 1)
```

## Key Dependencies

### Maven Dependencies (`pom.xml`)

1. **spring-ai-starter-mcp-client**

   - Role: MCP client functionality
   - Enables: Connection to MCP servers, tool discovery, stdio communication

2. **spring-ai-starter-model-anthropic**

   - Role: Anthropic Claude integration
   - Enables: AI model interaction via Anthropic API

3. **spring-boot-starter-webflux**

   - Role: Reactive web capabilities
   - Enables: Non-blocking I/O for MCP communication

4. **spring-boot-starter-web**
   - Role: Web infrastructure (though no HTTP endpoints exposed)
   - Enables: Spring Boot application context

## Configuration Files

### `application.properties`

```properties
# Application type - reactive for non-blocking MCP communication
spring.main.web-application-type=reactive

# Anthropic API configuration
spring.ai.anthropic.api-key=${ANTHROPIC_API_KEY}

# MCP client configuration
spring.ai.mcp.client.stdio.servers-configuration=classpath:/mcp-servers-config.json
```

### `mcp-servers-config.json`

```json
{
  "mcpServers": {
    "brave-search": {
      "command": "/path/to/brave-search-mcp-server",
      "args": [],
      "env": {
        "BRAVE_API_KEY": "${BRAVE_API_KEY}"
      }
    }
  }
}
```

## What This Application Is NOT

❌ **Not a Web Application**: No HTTP endpoints, no REST API, no web pages
❌ **Not a Separate Frontend**: The UI is part of the same Spring Boot process
❌ **Not Just an MCP Client**: It's a complete chatbot application that uses MCP
❌ **Not Multi-Process**: Single JVM process (except external MCP servers)

## What This Application IS

✅ **Unified Spring Boot Application**: All components in one process
✅ **MCP Client Application**: Uses MCP to connect to external tools
✅ **Interactive Chatbot**: Terminal-based conversational interface
✅ **AI-Powered Assistant**: Uses Claude for natural language processing
✅ **Tool-Using Agent**: Can perform web searches via MCP tools

## Runtime Behavior

When you run `./mvnw spring-boot:run`:

1. **Spring Boot starts**
2. **MCP client initializes** and launches Brave Search MCP server
3. **Tools are discovered** from the MCP server
4. **CommandLineRunner executes** and starts the chat loop
5. **Terminal UI displays** "I am your AI assistant"
6. **User interaction begins** - waiting for input
7. **Application runs continuously** until Ctrl-C

## Memory and State Management

- **Conversation History**: Maintained in-memory via `MessageWindowChatMemory`
- **Session Scope**: Lasts for the duration of the application run
- **No Persistence**: Conversation history lost on restart
- **Thread-Safe**: Single-threaded command-line interface

## Technology Stack Summary

| Component          | Technology                        |
| ------------------ | --------------------------------- |
| Framework          | Spring Boot 3.3.5                 |
| Language           | Java 17                           |
| AI Model           | Anthropic Claude (API)            |
| AI Framework       | Spring AI 1.1.0                   |
| MCP Implementation | Spring AI MCP Client              |
| External Tool      | Brave Search MCP Server (Node.js) |
| UI                 | Command-line (Java Scanner)       |
| Build Tool         | Maven                             |
| Communication      | stdio (for MCP), HTTPS (for APIs) |

## Conclusion

This is a **single, integrated Spring Boot application** that acts as an MCP client while providing its own command-line chatbot interface. It's not a frontend/backend split - it's an all-in-one console application that demonstrates how to build an AI assistant that can use external tools via the Model Context Protocol.

The application showcases:

- How to integrate MCP into a Spring Boot app
- How to build a conversational AI with tool-calling capabilities
- How to maintain conversation context
- How to create a simple but effective terminal-based chat interface
