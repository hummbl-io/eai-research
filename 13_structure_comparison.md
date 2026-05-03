# eAI-Research Structure Comparison

## Current eAI-Research State

| Metric | Value |
|--------|-------|
| Files | 13 markdown documents |
| Total Size | ~130KB |
| Git-tracked | ❌ No (local directory only) |
| Has README | ✅ Yes |
| Has CLAUDE.md | ❌ No |
| Package structure | ❌ No (flat file structure) |

---

## Comparison to Other PROJECTS

### By Size (Top 10)

| Repo | Files | Size | Git? |
|------|-------|------|------|
| NemoClaw | 10,993 | 330 MB | ✅ |
| _worktrees | 22,070 | 267 MB | ✅ |
| founder-mode-gates-consume | 9,929 | 252 MB | ✅ |
| founder-mode | 8,475 | 180 MB | ✅ |
| **eAI-research** | **13** | **0.13 MB** | ❌ |
| hummbl-governance | ~100 | ~5 MB | ✅ |
| hummbl-alignment | ~10 | <1 MB | ✅ |

**Observation:** eAI-research is tiny compared to other repos - it's a pure documentation/research repo with no code.

---

## Comparison to Similar Research Repos

### hummbl-governance (most aligned)

```
hummbl-governance/
├── docs/              ← eAI has flat structure, no docs/
├── src/              ← eAI has no src/ (just markdown)
├── tests/            ← eAI has no tests/
├── pyproject.toml    ← eAI has no package config
├── README.md         ← eAI has ✅
├── CLAUDE.md         ← eAI missing ❌
└── .github/          ← eAI has no CI/CD
```

### hummbl-alignment (newer, smaller)

```
hummbl-alignment/
├── docs/
├── src/
├── tests/
├── README.md         ← eAI has ✅
├── CLAUDE.md         ← eAI missing ❌
└── pyproject.toml    ← eAI missing
```

---

## What eAI-Research Has (That Others Don't)

| Feature | Status | Notes |
|---------|--------|-------|
| Sequential numbered docs | ✅ Unique | 01-12 numbered |
| Open questions doc | ✅ Unique | 22 questions identified |
| Internal recon | ✅ Unique | Maps to existing assets |
| AAR (After Action Report) | ✅ Unique | Session receipts |
| CRAB risk mapping | ✅ Unique | Context-Research-Analysis-Brief |

---

## Gaps vs Standard Repo Structure

| Missing | Priority | Impact |
|---------|----------|--------|
| **Git tracking** | HIGH | Can't version, can't push to remote |
| **CLAUDE.md** | MEDIUM | No agent context instructions |
| **tests/** | LOW | Not applicable (docs only) |
| **src/** structure | LOW | Not applicable (not code) |
| **pyproject.toml** | LOW | Not applicable (not Python) |
| **CI/CD** | LOW | Not applicable yet |

---

## Structure Comparison Summary

| Dimension | eAI-Research | hummbl-governance | hummbl-alignment | Typical Research Repo |
|-----------|--------------|-------------------|------------------|----------------------|
| **Type** | Documentation | Python library | Python library | Varies |
| **Files** | 13 MD | ~100 code + 100 test | ~10 | Varies |
| **Git** | ❌ | ✅ | ✅ | ✅ |
| **README** | ✅ | ✅ | ✅ | ✅ |
| **CLAUDE.md** | ❌ | ✅ | ✅ | ✅ |
| **Package** | ❌ | ✅ pyproject.toml | ✅ pyproject.toml | ❌ |
| **Organization** | Flat (01-12) | Layered (src/tests/docs) | Layered | Layered |

---

## Recommendations

### To match standard structure

1. **Initialize git** - `git init` to enable version control
2. **Add CLAUDE.md** - Document agent instructions for this research
3. **Consider moving to Gitea** - Per AGENTS.md policy, solo HUMMBL repos go on Gitea

### To maintain uniqueness

1. **Keep sequential numbering** - 01-12 provides clear ordering
2. **Keep open questions doc** - Unique value
3. **Keep AAR** - Useful for session tracking

---

*Generated: 2026-05-03*