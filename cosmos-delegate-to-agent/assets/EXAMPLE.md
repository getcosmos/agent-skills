# Delegation Sequence Diagrams

## Parallel Execution (Independent Tasks)

```
TIME ──────────────────────────────────────────────────────────────►

Orchestrator    delegateToAgent(security)─────────────┐
    │           delegateToAgent(performance)──────────┼──► parallel
    │           delegateToAgent(codestyle)────────────┘
    │                    │
    │                    │ (all running simultaneously)
    │                    │
    │           ┌────────┴────────┐
    │           │   WAIT FOR ALL  │
    │           └────────┬────────┘
    │                    │
    ▼           ◄────────┴──────── results received
 COMPLETE       

Total time: ~max(security, performance, codestyle)
```

## Serial Execution (Dependent Tasks)

```
TIME ──────────────────────────────────────────────────────────────►

Orchestrator    delegateToAgent(architect, "design API")
    │                    │
    │                    ▼
    │           ┌─────────────────┐
    │           │  WAIT: design   │
    │           └────────┬────────┘
    │                    │
    │           delegateToAgent(developer, "implement API")
    │                    │
    │                    ▼
    │           ┌─────────────────┐
    │           │  WAIT: impl     │
    │           └────────┬────────┘
    │                    │
    │           delegateToAgent(developer, "write tests")
    │                    │
    │                    ▼
    │           ┌─────────────────┐
    │           │  WAIT: tests    │
    │           └────────┬────────┘
    │                    │
    ▼           ◄────────┘
 COMPLETE       

Total time: design + implement + tests (sequential)
```

## Mixed Execution (Dependency Graph)

```
TIME ──────────────────────────────────────────────────────────────►

TASKS:
  2.1 Create schema     (no deps)
  2.2 Create API types  (no deps)  
  2.3 Implement API     (requires 2.1, 2.2)
  2.4 Write tests       (requires 2.3)

Orchestrator    
    │           
    │  WAVE 1   delegateToAgent(dev, "2.1 schema")────┐
    │           delegateToAgent(dev, "2.2 types")─────┼─► parallel
    │                    │                            │
    │                    │ (both running)             │
    │                    │                            │
    │           ┌────────┴────────┐                   │
    │           │ WAIT: 2.1 & 2.2 │◄──────────────────┘
    │           └────────┬────────┘
    │                    │
    │  WAVE 2   delegateToAgent(dev, "2.3 implement API")
    │                    │
    │           ┌────────┴────────┐
    │           │   WAIT: 2.3     │
    │           └────────┬────────┘
    │                    │
    │  WAVE 3   delegateToAgent(dev, "2.4 tests")
    │                    │
    │           ┌────────┴────────┐
    │           │   WAIT: 2.4     │
    │           └────────┬────────┘
    │                    │
    ▼           ◄────────┘
 COMPLETE       

Total time: max(2.1, 2.2) + 2.3 + 2.4
            ─────────────   ───   ───
             parallel      serial serial
```

## Plan Update Timeline

```
TIME ──────────────────────────────────────────────────────────────►

PLAN STATE          ORCHESTRATOR ACTION
───────────────────────────────────────────────────────────────────

2.1 [ ] schema      ─┐
2.2 [ ] types       ─┼─► delegateToAgent (parallel)
                     │
                     ▼
2.1 [x] schema ✓    ◄── result received, update plan
2.2 [x] types ✓     ◄── result received, update plan
                     │
2.3 [ ] implement   ─┼─► delegateToAgent (serial, deps met)
                     │
                     ▼
2.3 [x] implement ✓ ◄── result received, update plan
                     │
2.4 [ ] tests       ─┼─► delegateToAgent (serial, dep met)
                     │
                     ▼
2.4 [x] tests ✓     ◄── result received, update plan

Phase 2: Complete ✓
```
