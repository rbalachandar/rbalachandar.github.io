# Agent Communication Patterns: Outline

## Title Options
- "Agent Communication Patterns: Message Passing vs Shared State"
- "How Multi-Agent Systems Talk to Each Other"
- "Designing Communication for Multi-Agent AI Systems"

## Abstract
Communication is the backbone of multi-agent systems. When agents collaborate, they need to share information, coordinate actions, and resolve conflicts. This post covers the fundamental patterns for agent communication, with practical examples and tradeoffs.

---

## Post Outline

### 1. Introduction (200 words)
- The communication problem in multi-agent systems
- Why it matters (coordination, consistency, performance)
- What this post covers (3 main patterns + examples)

### 2. Pattern 1: Message Passing (800 words)
- **How it works**: Agents send messages to each other
- **Implementation patterns**:
  - Direct addressing (agent-to-agent)
  - Broadcast (one-to-many)
  - Pub/sub (topic-based routing)
- **Pros**:
  - Loose coupling
  - Async by nature
  - Scales to many agents
  - Clear audit trail
- **Cons**:
  - Message ordering complexity
  - Need message IDs and correlation
  - Can be slow (message overhead)
- **Code example**:
  ```python
  # Using Contexo's provenance to track messages
  agent_a.send_message(
      to="agent_b",
      content="search_memory",
      query="recent decisions",
      correlation_id="msg_123"
  )

  agent_b.receive_message(msg)
  result = agent_b.process(query)

  agent_b.send_message(
      to="agent_a",
      content="search_response",
      result=result,
      correlation_id="msg_123"
  )
  ```
- **Real-world analogy**: Email system
- **When to use**: Distributed agents, async workflows

### 3. Pattern 2: Shared State (600 words)
- **How it works**: Agents read/write to shared memory
- **Implementation patterns**:
  - Shared knowledge base (Contexo persistent memory)
  - Shared working memory
  - State machines with shared state
- **Pros**:
  - Fast (no message overhead)
  - Simple to reason about
  - Natural for "shared context"
- **Cons**:
  - Tight coupling
  - Race conditions
  - Harder to debug
  - Need locking/coordination
- **Code example**:
  ```python
  from contexo import Contexo

  # Shared memory for all agents
  shared_ctx = Contexo(config=config)
  await shared_ctx.initialize()
  shared_ctx.set_conversation_id("team_knowledge")

  # Agent A writes a decision
  await shared_ctx.add_decision(
      content="DECISION: Use FastAPI for backend",
      agent_id="architect"
  )

  # Agent B reads it immediately
  decisions = await shared_ctx.search_memory("FastAPI decision")
  ```
- **Real-world analogy**: Whiteboard in meeting room
- **When to use**: Small teams, synchronous workflows, shared context

### 4. Pattern 3: Event-Driven Coordination (700 words)
- **How it works**: Agents emit events, others react
- **Implementation patterns**:
  - Event bus (Redis, Kafka)
  - State change notifications
  - Triggers and workflows
- **Pros**:
  - Decoupled (publishers don't know subscribers)
  - Easy to add new agents
  - Natural for "reactive" systems
- **Cons**:
  - Debugging is hard (event chains)
  - Event ordering issues
  - Can be over-engineering for simple cases
- **Code example**:
  ```python
  # Event emitter
  class EventBus:
      async def emit(self, event_type, data):
          for agent in self.subscribers.get(event_type, []):
              await agent.on_event(event_type, data)

  # Agent that emits events
  await event_bus.emit("decision_made", {
      "decision": "Use PostgreSQL",
      "by": "architect"
  })

  # Agent that reacts
  class DatabaseAgent:
      async def on_event(self, event_type, data):
          if event_type == "decision_made":
              await self.update_schema(data)
  ```
- **Real-world analogy**: Slack notifications
- **When to use**: Reactive workflows, many agents, event-driven systems

### 5. Comparison Table (300 words)
| Aspect | Message Passing | Shared State | Event-Driven |
|--------|----------------|--------------|--------------|
| Coupling | Low | High | Low |
| Latency | High | Low | Medium |
| Scalability | High | Low | High |
| Debugging | Easy | Medium | Hard |
| Best for | Distributed | Small teams | Reactive |

### 6. Hybrid Approaches (600 words)
- **Message passing + Shared Memory**: Messages for commands, shared memory for state
- **Events + Snapshots**: Events trigger actions, snapshots provide state recovery
- **Hierarchical**: Message passing between teams, shared state within team
- **Code example**:
  ```python
  class HybridAgent:
      def __init__(self):
          self.ctx = Contexo()  # Shared state
          self.mailbox = []      # Message queue

      async def coordinate(self, task):
          # Emit event
          await event_bus.emit("task_started", {"task": task})

          # Write to shared memory
          await self.ctx.add_decision(
              f"Started working on {task}",
              agent_id=self.id
          )

          # Send direct message
          await self.send_message("teammate", task)
  ```

### 7. Coordination Strategies (800 words)
- **Leader election**: One agent coordinates, others follow
  - Bully algorithm, Raft, or simple priority-based
  - Code example with Contexo (store leader in persistent memory)
- **Consensus**: Agents agree on decisions
  - Voting, majority rules, or expert-weighted
  - Code example: `await vote_decision(proposal, voters=[...])`
- **Negotiation**: Agents propose, counter-propose, agree
  - Multi-round communication
  - Useful for conflicting goals
- **Orchestration**: Central coordinator tells agents what to do
  - Simple but centralizes intelligence
  - Code example: Orchestrator agent that manages workflow

### 8. Conflict Resolution (700 words)
- **Types of conflicts**:
  - Data conflicts (two agents write same data)
  - Goal conflicts (agents want different outcomes)
  - Resource conflicts (both want the same resource)
- **Resolution strategies**:
  - **Timestamp ordering**: Last write wins (with vector clocks)
  - **Priority-based**: Higher priority agent wins
  - **Negotiation**: Agents communicate to resolve
  - **Escalation**: Send to human/manager agent
- **Code example**:
  ```python
  from contexo import Contexo

  class ConflictResolver:
      async def resolve(self, agent_a, agent_b, conflict):
          # Check priority
          if agent_a.priority > agent_b.priority:
              return agent_a.decision

          # Check timestamp
          if agent_a.timestamp > agent_b.timestamp:
              return agent_a.decision

          # Negotiate
          proposal = await self.negotiate(agent_a, agent_b)
          return proposal
  ```
- **Using provenance**: Track who changed what, when (Contexo does this!)
- **Real-world example**: Database agents with conflicting writes

### 9. Choosing the Right Pattern (500 words)
- Decision tree:
  - Few agents (<5)? → Shared state is fine
  - Many agents (>10)? → Message passing or events
  - Need audit trail? → Message passing
  - Reactive system? → Events
  - Real-time coordination? → Shared state
- **Cheat sheet**: Quick reference table

### 10. Practical Example: Multi-Agent Research Team (1000 words)
- **Scenario**: 3 agents — Researcher, Writer, Editor
- **Communication setup**:
  - Shared memory for common knowledge
  - Messages for task assignments
  - Events for milestones
- **Code walkthrough**: Full working example with Contexo
- **Why this mix**: Shows when to use each pattern

### 11. Common Pitfalls (400 words)
- Over-engineering simple problems
- Not handling failure (what if agent crashes?)
- Message loss (no delivery guarantees)
- Race conditions in shared state
- Debugging distributed systems

### 12. Tools and Libraries (300 words)
- **Contexo**: Shared memory + provenance
- **LangGraph**: Agent orchestration
- **CrewAI**: Multi-agent frameworks
- **Redis Pub/Sub**: Event streaming
- **RabbitMQ**: Message queues

### 13. Conclusion (200 words)
- No "one size fits all" — choose based on your use case
- Start simple, add complexity as needed
- Communication is the hardest part of multi-agent systems
- Test early, test often

---

## Code Examples to Build

### Example 1: Message Passing with Provenance
```python
"""
Message passing with full provenance tracking.
Each message is traceable through the system.
"""
from contexo import Contexo
from datetime import datetime

class Agent:
    def __init__(self, name: str, ctx: Contexo):
        self.name = name
        self.ctx = ctx
        self.message_id = 0

    async def send_message(self, to: str, content: str,
                          conversation_id: str):
        self.message_id += 1
        msg_id = f"{self.name}_msg_{self.message_id}"

        # Store message in shared memory (for provenance)
        await self.ctx.add_message(
            content=f"To {to}: {content}",
            role="agent_message",
            metadata={
                "from": self.name,
                "to": to,
                "message_id": msg_id,
                "timestamp": datetime.utcnow().isoformat(),
            },
            conversation_id=conversation_id
        )

        # In real system, would send to message bus here
        return msg_id

    async def receive_message(self, msg_id: str,
                             conversation_id: str):
        # Retrieve from shared memory
        results = await self.ctx.search_memory(
            query=f"message_id:{msg_id}",
            conversation_id=conversation_id
        )
        return results[0] if results else None
```

### Example 2: Shared State Coordination
```python
"""
Shared state coordination with conflict resolution.
"""
from contexo import Contexo
from typing import Any, Dict
from datetime import datetime

class SharedMemoryCoordinator:
    def __init__(self, ctx: Contexo):
        self.ctx = ctx
        self.locks: Dict[str, str] = {}  # key -> agent_id

    async def write_state(self, key: str, value: Any,
                          agent_id: str, conversation_id: str):
        # Check if locked by another agent
        if key in self.locks and self.locks[key] != agent_id:
            raise ValueError(f"{key} is locked by {self.locks[key]}")

        # Write with provenance
        await self.ctx.add_message(
            content=f"{key} = {value}",
            role="state_update",
            metadata={
                "key": key,
                "agent_id": agent_id,
                "timestamp": datetime.utcnow().isoformat(),
            },
            conversation_id=conversation_id
        )

        # Acquire lock
        self.locks[key] = agent_id

    async def read_state(self, key: str,
                        conversation_id: str):
        results = await self.ctx.search_memory(
            query=key,
            conversation_id=conversation_id,
            limit=1
        )
        return results[0] if results else None
```

### Example 3: Event-Driven System
```python
"""
Event-driven multi-agent system.
"""
from typing import Callable, Dict, List
from dataclasses import dataclass

@dataclass
class Event:
    type: str
    data: dict
    timestamp: float

class EventBus:
    def __init__(self):
        self.subscribers: Dict[str, List[Callable]] = {}

    def subscribe(self, event_type: str, handler: Callable):
        if event_type not in self.subscribers:
            self.subscribers[event_type] = []
        self.subscribers[event_type].append(handler)

    async def emit(self, event_type: str, data: dict):
        event = Event(
            type=event_type,
            data=data,
            timestamp=datetime.utcnow().timestamp()
        )

        for handler in self.subscribers.get(event_type, []):
            await handler(event)

class ReactiveAgent:
    def __init__(self, name: str, event_bus: EventBus):
        self.name = name
        self.event_bus = event_bus
        self.setup_handlers()

    def setup_handlers(self):
        self.event_bus.subscribe("decision_made", self.on_decision)
        self.event_bus.subscribe("task_complete", self.on_task_complete)

    async def on_decision(self, event: Event):
        if event.data.get("agent") != self.name:
            # React to other agent's decision
            await self.update_context(event.data)

    async def on_task_complete(self, event: Event):
        # Start next task
        await self.pick_next_task()
```

### Example 4: Complete Multi-Agent System
```python
"""
Complete example: Research team with 3 agents.
Demonstrates message passing, shared state, and events.
"""
from contexo import Contexo
import asyncio

class ResearchAgent:
    def __init__(self, ctx: Contexo, event_bus):
        self.ctx = ctx
        self.event_bus = event_bus
        self.decisions = []

    async def research_topic(self, topic: str):
        # Research and store findings in shared memory
        await self.ctx.add_message(
            content=f"Research finding on {topic}: ...",
            metadata={"type": "research", "topic": topic},
            role="researcher"
        )

        # Emit event
        await self.event_bus.emit("research_complete", {
            "topic": topic,
            "agent": "researcher"
        })

class WriterAgent:
    def __init__(self, ctx: Contexo, event_bus):
        self.ctx = ctx
        self.event_bus = event_bus
        self.event_bus.subscribe("research_complete", self.on_research_complete)

    async def on_research_complete(self, event):
        # Read research from shared memory
        findings = await self.ctx.search_memory(event.data["topic"])

        # Write draft
        await self.ctx.add_message(
            content=f"Draft based on {event.data['topic']}: ...",
            metadata={"type": "draft"},
            role="writer"
        )

class EditorAgent:
    def __init__(self, ctx: Contexo, event_bus):
        self.ctx = ctx
        self.event_bus = event_bus
        self.event_bus.subscribe("draft_ready", self.on_draft_ready)

    async def on_draft_ready(self, event):
        # Review and edit
        drafts = await self.ctx.search_memory("draft")
        # ... editing logic ...

        # Send feedback to writer
        await self.ctx.add_message(
            content="Editor feedback: ...",
            metadata={"type": "feedback", "for": "writer"},
            role="editor"
        )

async def main():
    ctx = Contexo(config=local_config())
    await ctx.initialize()

    event_bus = EventBus()

    researcher = ResearchAgent(ctx, event_bus)
    writer = WriterAgent(ctx, event_bus)
    editor = EditorAgent(ctx, event_bus)

    # Run the workflow
    await researcher.research_topic("LLM memory systems")
    # Events cascade through the system...
```

---

## References to Include

- "Multi-Agent Systems" by Wooldridge
- "The Anatomy of Agent Communication" — academic paper
- LangGraph documentation
- CrewAI examples
- Contexo provenance docs

---

## Visuals to Create

1. **Architecture diagrams** (Mermaid):
   - Message passing flow
   - Shared memory access
   - Event bus topology

2. **Sequence diagrams**:
   - Agent A → Agent B → Agent A (request-response)
   - Event cascade (one event → multiple reactions)
   - Conflict resolution flow

3. **Comparison table**: (already outlined)

4. **Code snippets**: (already outlined)

---

## Writing Tips

- Be concrete with examples
- Use Contexo where relevant (shows your work)
- Acknowledge tradeoffs (no perfect solution)
- Link to your code/Contexo repo
- Keep it practical (not just theory)

---

## SEO Keywords

- Multi-agent communication
- Agent coordination patterns
- Message passing vs shared state
- AI agent architecture
- Multi-agent systems design
- Agent conflict resolution
- Event-driven AI systems

---

## Estimated Length

- 4000-5000 words
- 15-20 min read time
- 5-7 code examples
- 3-4 diagrams

---

## Call to Action

At the end, add:
- "Try the examples with Contexo: [GitHub link]"
- "Next post: [teaser]"
- "Follow for more AI engineering content"
