# 🎯 ACS-Manager Architecture

## Component Overview

```
                    ┌────────────────────┐
                    │    ACS-Manager     │
                    │   Orchestrator     │
                    └─────────┬──────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
   ┌────▼─────┐         ┌────▼─────┐         ┌────▼─────┐
   │ Request  │         │ Project  │         │Brainstorm│
   │  Router  │         │ Manager  │         │Facilitator│
   └────┬─────┘         └────┬─────┘         └────┬─────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
                  ┌───────────┼───────────┐
                  │           │           │
            ┌─────▼─────┐ ┌──▼──┐ ┌──────▼──────┐
            │ ACS-Voice │ │Tasks│ │ACS-Voice-   │
            │ (Delegate)│ │ DB  │ │Agent(Assign)│
            └───────────┘ └─────┘ └─────────────┘
```

## Connection Points

### Incoming Connections
- **From User**: Project requests, questions, commands
- **From Agents**: Status updates, collaboration requests

### Outgoing Connections
- **To ACS-Voice**: Telephony tasks, IVR configurations
- **To ACS-Voice-Agent**: AI voice tasks, model configurations
- **To Database**: Project storage, context management

## Database Schema

```sql
-- Project Management
project_context (
    id, project_name, status, 
    assigned_agents[], created_at
)

-- Task Assignment
project_tasks (
    id, project_id, agent_name,
    task_description, status
)

-- Collaboration Rules
agent_collaboration_rules (
    pattern, primary_agent,
    supporting_agents[]
)
```

## Request Routing Logic

```python
# Pattern matching for agent assignment
routing_patterns = {
    "voice|call|phone": "ACS-Voice",
    "ai|whisper|livekit": "ACS-Voice-Agent",
    "complex|build|create": ["ACS-Voice", "ACS-Voice-Agent"]
}
```

## API Endpoints

- `POST /orchestrate` - Route request to appropriate agent
- `GET /projects` - List active projects
- `POST /brainstorm` - Initiate multi-agent collaboration
- `GET /status/{project_id}` - Project status

---
*Part of AustenTel ACS Platform*
