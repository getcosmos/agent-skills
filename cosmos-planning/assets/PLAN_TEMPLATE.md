# {NNN}: {Title}

**Status**: Draft  
**Created**: {YYYY-MM-DD}  
**Author**: {author or "AI-assisted planning session"}

---

## Overview

{2-3 sentences: What does this plan accomplish? Why does it matter?}

## Goals

1. **{Goal Name}** - {Why this matters, what success looks like}
2. **{Goal Name}** - {Brief explanation}

---

## Architecture

{High-level design: diagrams, data flow, component relationships}

```
┌─────────────────┐     ┌─────────────────┐
│   Component A   │────▶│   Component B   │
└─────────────────┘     └─────────────────┘
```

---

## Dependencies

**External Packages**:
- `{package}@^{version}` - {Purpose}

**Internal Modules**:
- `src/{module}/` - {What it provides}

**Related Plans**:
- [{Plan NNN}]({NNN}-{plan-name}.md) - {Why it's related}

---

## References

- [{Description}]({url})
- [{Related file}]({relative-path})

---

## Implementation Phases

### Phase 1: {Phase Title}

**Status**: Not Started  
**Depends on**: None

#### Context

{Background info agents need: relevant files, current state, patterns to follow}

#### Tasks

##### 1.1 {Task Title}
**Status**: ☐ Not Started  
**Requires**: None  
**Acceptance Criteria**: {What "done" looks like - specific, testable}

**Context**:
- File: `src/path/to/file.ts`
- Pattern: {Existing pattern to follow or reference}

**Sub-tasks**:
- [ ] {Specific technical step with file/function names}
- [ ] {Implementation detail}
- [ ] Add unit tests in `tests/{path}/{file}.test.ts`
- [ ] **Verify**: `npm test {pattern}` passes

**TDD**:
- [ ] `tests/{path}/{file}.test.ts` created first with failing tests
- [ ] `tests/{path}/{file}.test.ts` passes after fully integrated

##### 1.2 {Task Title}
**Status**: ☐ Not Started  
**Requires**: 1.1  
**Acceptance Criteria**: {Specific, testable}

**Context**:
- File: `src/path/to/file.ts`

**Sub-tasks**:
- [ ] {Step}
- [ ] {Step}
- [ ] **Verify**: `npm test {pattern}` passes

**TDD**:
- [ ] `tests/path/to/file.test.ts` created first with failing tests
- [ ] `tests/path/to/file.test.ts` passes after fully integrated

##### 1.3 Phase 1 Verification
**Status**: ☐ Not Started  
**Requires**: 1.1, 1.2  
**Acceptance Criteria**: All Phase 1 features work together end-to-end

**Sub-tasks**:
- [ ] Run full test suite: `npm test`
- [ ] Run build: `npm build`
- [ ] Run lint: `npm lint`
- [ ] Manual integration test: {describe end-to-end behavior to verify}


---

### Phase 2: {Phase Title}

**Status**: Not Started  
**Depends on**: Phase 1

#### Context

{Background info for this phase}

#### Tasks

##### 2.1 {Task Title}
**Status**: ☐ Not Started  
**Requires**: None  
**Acceptance Criteria**: {Specific, testable}

**Context**:
- File: `src/path/to/file.ts`

**Sub-tasks**:
- [ ] {Step}
- [ ] {Step}
- [ ] **Verify**: `npm test {pattern}` passes

**TDD**:
- [ ] `tests/path/to/file.test.ts` created first with failing tests
- [ ] `tests/path/to/file.test.ts` passes after fully integrated

##### 2.2 Phase 2 Verification
**Status**: ☐ Not Started  
**Requires**: 2.1  
**Acceptance Criteria**: All Phase 2 features work together end-to-end

**Sub-tasks**:
- [ ] Run full test suite: `npm test`
- [ ] Run build: `npm build`
- [ ] Run lint: `npm lint`
- [ ] Manual integration test: {describe end-to-end behavior to verify}


