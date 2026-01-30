# Solid Cable
<p class="text-gray-400">Real-time updates without Redis</p>

<div class="grid grid-cols-2 gap-8 mt-8">

<div class="text-left">

<div v-click class="mb-4">

**What is it?**
- Database-backed adapter for Action Cable
- Uses SQLite instead of Redis
- Part of Rails 8 "Solid" trio

</div>

<div v-click class="mb-4">

**Why use it?**
- Simple deployment (no external dependencies)
- Perfect for small/medium apps
- Zero-config WebSockets

</div>

</div>

<div v-click class="flex items-center justify-center">

```mermaid {scale: 0.7}
graph TD
    A[Browser] -->|WebSocket| B[Action Cable]
    B --> C[Solid Cable Adapter]
    C --> D[(SQLite)]
    D -->|polling 100ms| C
```

</div>

</div>

---

# How It Works

<div class="mt-6">

```mermaid {scale: 0.8}
sequenceDiagram
    participant B as Browser
    participant R as Rails Server
    participant Q as Solid Queue
    participant C as Solid Cable
    participant M as Mastra API

    B->>R: Click "Run AI"
    R->>Q: Enqueue job
    R-->>B: Response (button: pending)

    Q->>M: Call AI workflow
    M-->>Q: AI result

    Q->>C: broadcast_replace_to()
    Note over C: INSERT into SQLite

    C-->>B: WebSocket push
    Note over B: Turbo Stream updates DOM
```

</div>

---

# Configuration

<div class="grid grid-cols-2 gap-6 mt-6">

<div>

### config/cable.yml

```yaml {all|2|5|6}
production:
  adapter: solid_cable
  connects_to:
    database:
      writing: cable
  polling_interval: 0.1.seconds
  message_retention: 1.day
```

</div>

<div v-click>

### Gemfile

```ruby
gem "solid_cable"
gem "solid_queue"
gem "solid_cache"
```

<p class="text-sm text-gray-400 mt-4">
  The "Solid" trio — all on SQLite!
</p>

</div>

</div>

---

# Usage in Code

<div class="grid grid-cols-2 gap-6 mt-4">

<div>

### View (subscribe)

```erb {all|2|5}
<%# Subscribe to channel %>
<%= turbo_stream_from "admin_question_42" %>

<%# Element to update %>
<div id="visual_context_42">
  <%= render "visual_context" %>
</div>
```

</div>

<div v-click>

### Job (broadcast)

```ruby {all|2-3|4-7}
# After AI workflow completes
Turbo::StreamsChannel.broadcast_replace_to(
  "admin_question_42",
  target: "visual_context_42",
  partial: "visual_context",
  locals: { question: @question }
)
```

</div>

</div>

<div v-click class="mt-8 p-4 bg-amber-500/10 rounded-lg">

**Result:** DOM updates instantly without page reload!

</div>

---

# Solid Cable vs Redis

<div class="mt-8">

| | Solid Cable | Redis |
|---|:---:|:---:|
| External dependencies | ❌ None | ✅ Redis server |
| Latency | ~100ms | ~1ms |
| Scaling | Single server | Horizontal |
| Deploy complexity | Simple | Medium |
| Best for | MVP, small apps | High-load |

</div>

<div v-click class="mt-8 text-center">

<p class="text-2xl text-amber-400">
  Perfect choice for Gaiare!
</p>

<p class="text-gray-400 text-sm mt-2">
  ~100 users, admin panel with AI workflows
</p>

</div>
