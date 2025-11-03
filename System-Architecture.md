## System Overview

The system is structured as a modular, self-contained system. Each module defines a discrete stage of the resume and cover letter generation process. Modules are designed to be readable by both humans and the LLM, maintaining clarity and transparency throughout the workflow.

### Core Principles

1. **Modularity:** Each major function—parsing, tailoring, finalizing, skills generation, and cover letter creation—exists as its own clearly defined module. This design allows isolated updates without affecting the entire system.
    
2. **Transparency:** Every instruction, rule, and schema is written in plain language. The user can read, understand, and modify the system without needing code-level knowledge.
    
3. **Traceability:** Each output is tied to a source—requirements from the job post or experience items from the user. This ensures that every bullet, skill, or claim can be traced back to verified evidence.
    
4. **Collaboration:** The workflow is designed for iterative refinement between user and system. The LLM executes logic; the user provides context, judgment, and final approval.
    
5. **Ephemerality:** Sessions are self-contained. The system does not store or reference data between chats; all context exists only within the current session.
    

### System Components

The document is divided into three core component types:

- **System-Instructions.md** — Define workflow logic and behavior (e.g., Parse, Tailor, Finalize, Additional Skills, Cover Letter).
    
- **User-Info.md** — Contain data provided by the user, such as User Information, Core Experience, and Additional Skills.
    
- **System-Documentation** — Explain how to structure or maintain inputs (e.g., Skills Schema, Experience Schema).
    

Together, these components form a complete, transparent ecosystem that allows the LLM to interpret, execute, and refine resume materials in collaboration with the user.

---

## Document Structure

The system is intentionally designed as a single, modular markdown document. Each major section represents a functional or informational component of the system. The document uses consistent naming conventions, clear headers, and divider comments to maintain readability and traceability.

### Organizational Layout

1. **System-Documentation.md** — Introduces the purpose, scope, and usage of the system.
    
2. **System-Instructions.md** — Define the logical stages of operation (Manifest, Workflow, Parse, Skill Check, Tailor, Finalize, Additional Skills, Cover Letter).
    
3. **User-Info.md** — Contain data the user maintains and updates, such as Experience, Additional Skills, and User Info.
    

### Formatting Conventions

- Each major section begins with a **level-one (`#`) header** and uses subsequent levels for sub-sections.
    
- Visual dividers mark boundaries between modules using the following pattern:
    
    ```html
    <!-- ——————— ############ ——————— -->
    <!-- ——————— MODULE BREAK ——————— -->
    <!-- ——————— ############ ——————— -->
    ```
    
- Headings always start with the module name, prefixed by its function (e.g., `# User Information - Experience`, `# User Instruction - Skills Schema`).
    
- Rules, inputs, and directives within each module follow a standardized structure for consistency and machine readability.
    

### Module Types at a Glance

|Type|Purpose|Editable by User|
|---|---|---|
|**System-Instructions.md**|Executes logic and workflow steps|No (except to adjust rules or workflow order)|
|**User-Info.md**|Contains user-provided data (Experience, Skills, etc.)|Yes|
|**System-Documentation.md**|Guides how to maintain and structure data|Yes|

This organization ensures that both humans and the LLM can interpret the system efficiently, supporting readability, modularity, and future extensibility.

---