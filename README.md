# AI Chatbot with MCP Weather Tools

A Spring Boot chatbot application with real-time streaming responses, powered by Anthropic's Claude and Model Context Protocol (MCP) for weather information.

## Features

- 🤖 **AI-Powered Chat**: Uses Anthropic Claude for intelligent responses
- 🌦️ **Weather Tools**: Access real-time weather data via MCP SSE server
- ⚡ **Real-Time Streaming**: See responses appear word-by-word using SSE
- 💬 **Chat Memory**: Maintains conversation context automatically
- 🎨 **Modern UI**: Clean, responsive web interface

## Architecture

- **Backend**: Spring Boot 3.3.5 with Spring AI
- **LLM**: Anthropic Claude via Spring AI
- **MCP Integration**: SSE transport for tool communication
- **Frontend**: Vanilla JavaScript with SSE streaming

## Prerequisites

- Java 17 or higher
- Maven 3.6+
- Anthropic API key (Get one at https://console.anthropic.com/)
- Weather MCP server running on port 8080

## Setup

1. **Clone the repository**

   ```bash
   git clone <your-repo-url>
   cd brave-chatbot
   ```

2. **Configure environment variables**

   Set your environment variables (or use a `.env` file):

   ```bash
   export ANTHROPIC_API_KEY='your-anthropic-api-key-here'
   export WEATHER_MCP_URL='http://localhost:8080'
   ```

3. **Start the Weather MCP server**

   Make sure your weather MCP server is running on port 8080

4. **Build and run the application**

   ```bash
   ./mvnw clean package
   ./mvnw spring-boot:run
   ```

5. **Open in browser**

   Navigate to http://localhost:8082

## Configuration

### Environment Variables

| Variable            | Description            | Default                 |
| ------------------- | ---------------------- | ----------------------- |
| `ANTHROPIC_API_KEY` | Your Anthropic API key | Required                |
| `WEATHER_MCP_URL`   | Weather MCP server URL | `http://localhost:8080` |

### Application Properties

Key configuration in `src/main/resources/application.properties`:

```properties
# Server configuration
server.port=8082
spring.main.web-application-type=reactive

# Anthropic API
spring.ai.anthropic.api-key=${ANTHROPIC_API_KEY}

# MCP SSE Connection
spring.ai.mcp.client.sse.connections.weather-api.url=${WEATHER_MCP_URL}
```

## Usage

### Web Interface

1. Open http://localhost:8082 in your browser
2. Type your message in the input field
3. Press Enter or click Send
4. Watch the AI response stream in real-time

### Example Questions

- "What's the weather in San Francisco?"
- "Tell me the weather in Tokyo"
- "How's the weather in London today?"

### API Endpoint

**POST** `/api/chat/stream`

Request body:

```json
{
  "message": "What's the weather in San Francisco?"
}
```

Response: Server-Sent Events (SSE) stream with text chunks

## Project Structure

```
brave-chatbot/
├── src/
│   └── main/
│       ├── java/
│       │   └── org/springframework/ai/mcp/samples/brave/
│       │       ├── Application.java        # Main Spring Boot app
│       │       └── ChatController.java     # SSE streaming endpoint
│       └── resources/
│           ├── application.properties      # App configuration
│           └── static/
│               └── index.html             # Chat UI
├── .env.example                           # Environment template
├── .gitignore                            # Git ignore rules
├── pom.xml                               # Maven dependencies
└── README.md                             # This file
```

## How It Works

1. **User Input**: User types a message in the web UI
2. **Request**: Frontend sends POST request to `/api/chat/stream`
3. **AI Processing**: Spring AI's ChatClient processes the message
4. **Tool Calling**: If weather info is needed, MCP client calls the weather server via SSE
5. **Streaming Response**: Claude's response streams back to the frontend word-by-word
6. **Display**: UI updates in real-time as chunks arrive

## MCP Integration

This app uses the Model Context Protocol (MCP) to connect to tool servers:

- **Transport**: SSE (Server-Sent Events)
- **Connection**: Configured in `application.properties`
- **Tools**: Automatically discovered from MCP server
- **Provider**: `SyncMcpToolCallbackProvider` handles tool execution

## Development

### Build

```bash
./mvnw clean package
```

### Run tests

```bash
./mvnw test
```

## Security

⚠️ **Important**: Never commit your API keys to version control!

- API keys are loaded from environment variables
- Use environment variables or a `.env` file (excluded from git)
- Never hardcode sensitive data in `application.properties`

## Troubleshooting

### Application fails to start

**Error**: `Client failed to initialize by explicit API call`

- **Solution**: Make sure the Weather MCP server is running on the configured port

**Error**: `401 Unauthorized`

- **Solution**: Check that your `ANTHROPIC_API_KEY` is valid

### No streaming in browser

- **Check**: Browser developer console for errors
- **Verify**: Backend is running on port 8082
- **Test**: Try `curl -N -X POST http://localhost:8082/api/chat/stream -H "Content-Type: application/json" -d '{"message":"hello"}'`

## Technologies

- [Spring Boot 3.3.5](https://spring.io/projects/spring-boot)
- [Spring AI 1.1.0](https://spring.io/projects/spring-ai)
- [Anthropic Claude](https://www.anthropic.com/claude)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Server-Sent Events (SSE)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)

## License

MIT License - Feel free to use this project for learning and development
</dependency>

```

This provides similar functionality but uses a WebFlux-based SSE transport implementation, recommended for production deployments.
```
