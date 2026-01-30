<h2 class="!text-2xl !mb-1">Gaiare — How It All Connects</h2>

<div class="flex justify-center mt-1">

```mermaid {theme: 'dark', scale: 0.62}
graph LR
    Browser["🌐 Browser<br/>Turbo + Stimulus"]

    subgraph RAILS["🚂 Rails 8.1"]
        direction TB
        App["App Server"]
        SQLite[("SQLite")]
        SQ["Solid Queue"]
        SC["Solid Cache"]
        App --> SQLite
        App --> SQ
        App --> SC
        FSRS["📊 FSRS<br/>Spaced Repetition"]
        App --> FSRS
    end

    subgraph MASTRA["🤖 Mastra AI"]
        direction TB
        MServer["Orchestrator"]
        Agents["🔍 Inspector · ⚖️ Lawyer<br/>📚 Teacher · 🎨 Artwork · 💬 AI Assistant"]
        MServer --> Agents
    end

    LLMs["🧠 LLM Providers<br/>OpenAI GPT-4o · DeepSeek · Gemini"]
    Typesense["📖 Typesense Cloud<br/>RAG: Laws · Signs · Markings"]

    Browser <-->|"HTTP"| App
    App -->|"API"| MServer
    Agents -->|"completions"| LLMs
    Agents -->|"RAG"| Typesense

    style RAILS fill:#1e293b,stroke:#f87171,color:#f87171
    style MASTRA fill:#1e293b,stroke:#a78bfa,color:#a78bfa
```

</div>

<!--
This is the full architecture of Gaiare. The browser talks to Rails via Hotwire — Turbo Frames and Streams for SPA-like navigation, Stimulus for JavaScript sprinkles. Rails stores everything in SQLite and uses Solid Queue for background jobs. When Rails needs AI — to analyze an image, explain a question, or chat with a student — it calls the Mastra server over HTTP. Mastra orchestrates five specialized agents: Inspector analyzes what's in the image, Lawyer figures out the traffic rules, Teacher generates explanations, Artwork creates illustrations, and Giga Chat is the interactive AI driving instructor. These agents call OpenAI, DeepSeek, and Google Gemini for LLM completions, and Typesense Cloud for RAG search over Georgian traffic law.
-->
