
<img width="1208" height="386" alt="Screenshot 2025-07-29 121029" src="https://github.com/user-attachments/assets/7e3763b1-b786-4689-bdcd-8cbb7c21835e" />
<img width="725" height="786" alt="Screenshot 2025-07-29 121956" src="https://github.com/user-attachments/assets/3362aafa-7135-48eb-849c-af67bed38ca6" />



[Come è stato generato: Pagina https://mermaid.live/ codice tratto da https://github.com/microsoft/mcp-for-beginners/tree/main/00-Introduction]

Snippet: 

title: MCP Server Architecture and Component Interactions
description: A diagram showing how AI models interact with MCP servers and various tools, depicting the request flow and server components including Tool Registry, Authentication, Request Handler, and Response Formatter

graph TD
    Client[MCP Client/Application] -->|Sends Request| A
    A -->|Returns Response| Client

    A[AI Model in MCP Host] <-->|MCP Protocol| B[MCP Server]

    B <-->|Tool Interface| C[Tool 1: Web Search]
    B <-->|Tool Interface| D[Tool 2: Calculator]
    B <-->|Tool Interface| E[Tool 3: Database Access]
    B <-->|Tool Interface| F[Tool 4: File System]
    
    subgraph "MCP Server Components"
        B
        G[Tool Registry]
        H[Authentication]
        I[Request Handler]
        J[Response Formatter]
    end
    
    B <--> G
    B <--> H
    B <--> I
    B <--> J
    
    style A fill:#f9d5e5,stroke:#333,stroke-width:2px
    style B fill:#eeeeee,stroke:#333,stroke-width:2px
    style Client fill:#d5e8f9,stroke:#333,stroke-width:2px
    style C fill:#c2f0c2,stroke:#333,stroke-width:1px
    style D fill:#c2f0c2,stroke:#333,stroke-width:1px
    style E fill:#c2f0c2,stroke:#333,stroke-width:1px
    style F fill:#c2f0c2,stroke:#333,stroke-width:1px    
