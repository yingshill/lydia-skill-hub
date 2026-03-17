
```markdown
# 🚀 Lydia's AI Skill Hub

A centralized repository for agentic workflows and specialized playbooks designed for **Claude Code**.

## 🛠 Active Skills

### 1. Job Strategist (`/job-strategist`)
An end-to-end career strategist that handles market research, technical resume layering, and interview scripting.

- **Phase 1-2:** Market Intelligence & Org Mapping.
- **Phase 3-4:** Resume Layering & STAR Scripts (Gap/Risk/Bridge logic).
- **Phase 5-6:** Gap Analysis & KPI Mapping.
- **Integration:** Automated export to Notion "project" database.

---

## 🏗 Setup & Installation

### 1. Requirements
- **Claude Code CLI** (Native installation recommended).
- **Node.js 20+** (For MCP tools).
- **GitHub CLI** (`gh`) for repository sync.

### 2. Connect Your "Bridges" (MCP)
This hub requires the **Notion MCP** to function correctly. Run the following in your terminal:
```bash
claude mcp add notion

```

### 3. Local Installation

To make these skills available globally on your machine, symlink the hub to your Claude config:

```bash
ln -s ~/Developer/lydia-skill-hub/.claude/skills ~/.claude/skills

```

---

## 🚦 Usage

Navigate to any directory containing a `resume.pdf` and a `jd.txt`, then run:

```bash
claude /job-strategist --resume "resume.pdf" --jd "jd.txt"

```

---

## 📜 Repository Rules (`CLAUDE.md`)

This repository follows the **Senior Architect** persona. All generated outputs must:

1. Use **"Gap, Risk, Bridge"** connectors for storytelling.
2. Prioritize **USDS Data Isolation** and **Operational Rigor** signaling.
3. Require explicit **"export"** confirmation before writing to Notion.

```

---

### **Lydia's "Professional Edge" Strategy**
By documenting the **MCP requirements** and **Trigger phrases** explicitly, you ensure that your "Agentic Library" stays functional even if you switch machines or share it with a collaborator.



### **Final Success Checklist**
| Component | Status | Purpose |
| :--- | :--- | :--- |
| **`README.md`** | Ready | Tells humans (and recruiters) what the hub does. |
| **`CLAUDE.md`** | Ready | Tells the AI agent how to behave across the repo. |
| **`.claude/skills/`** | Ready | Houses the actual logic for your agents. |
| **GitHub Remote** | Ready | Ensures your skills are backed up and versioned. |

### **Next Step**
**Would you like me to help you create a "Technical Interviewer" skill that can "read" the reports saved in your Notion and conduct a mock interview with you in the terminal?**

[Documenting and Sharing AI Agent Skills](https://www.youtube.com/watch?v=erkzROBDEFY)
This video explains the best practices for structuring and documenting your custom skills so they can be easily shared or reused across different development environments.


http://googleusercontent.com/youtube_content/13

```
