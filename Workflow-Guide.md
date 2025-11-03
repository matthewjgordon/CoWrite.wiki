## Intended Use Flow

The system is designed to guide the user and system through a repeatable, collaborative process for tailoring resumes and cover letters. Each session operates from start to finish within a single chat, ensuring accuracy, consistency, and efficiency.

### Step-by-Step Overview

1. **Start a new session.**  
    The user begins with a fresh chat and provides a job listing or posting by simply copy/pasting the full text directly into the LLM.
    
2. **System parses the listing.**  
    The **Parse** module analyzes the text to extract verbs, nouns, entities, and context from requirement sections (e.g., Responsibilities, Qualifications). Parsing happens silently; results are shown only if the user requests to see them.
    
3. **Optional user context.**  
    After parsing, the system may prompt once for optional context (e.g., themes to emphasize, tone preferences, terms to avoid). If no input is given, defaults are applied automatically.
    
4. **Skill alignment.**  
    The **Skill Check** module compares parsed skills and entities to the user’s Additional Skills list ("User-Info.md"), prompting the user only if new or unlisted skills are detected.
    
5. **Tailoring.**  
    The **Tailor** module uses the user’s Core Experience data ("User-Info.md") as the foundation for creating role-specific bullets. The system and user iterate to refine, consolidate, or adjust these bullets until finalized.
    
6. **Finalization.**  
    Once the tailored bullets are approved, the **Finalize** module orders and adjusts them for clarity, length, and impact. This is the stage where the user copies their finalized bullets into their resume for use.
    
7. **Skills block creation.**  
    The **Additional Skills** module generates a polished, job-relevant block of tools, platforms, and frameworks based on both the Additional Skills list ("User-Info.md") and the parsed job data.
    
8. **Cover letter generation.**  
    Upon request, the **Cover Letter** module drafts a role-specific letter aligned to the company tone and priorities, referencing verified achievements from Experience.
    

---

## Session Behavior

Each session operates entirely within a single chat, ensuring that all context, data, and workflow steps remain contained and consistent. Nothing is stored or recalled between sessions, allowing each interaction to start fresh and adapt fully to the new job listing.

> **Important Privacy Note:**  
> This system does not include any instructions for storing, recalling, or transmitting user data between sessions. All information remains within the local context of the current chat.  
> However, users should understand that actual data handling depends on the language model and platform in use (e.g., an LLM interface, local deployment, or API). Each provider maintains its own policies regarding memory, logging, and data retention.  
> Users are encouraged to review their provider’s privacy documentation to understand how session data may be processed or stored beyond the scope of this system.

### Core Characteristics

1. **Ephemeral Context**  
    The system retains information only for the duration of the current session. Once the chat ends, all context—including parsed data, tailored bullets, and user inputs—is cleared automatically.
    
2. **Modular Continuity**  
    Each module passes its relevant data forward through the workflow in-session (e.g., Parse → Skill Check → Tailor). The system preserves necessary context until the workflow is complete or reset.
    
3. **No Persistent Memory**  
    The system does not store any personal, professional, or job-related data across sessions. This ensures privacy, minimizes risk, and prevents unintentional bias from previous runs.
    
4. **Optional Context Capture**  
    At the end of the Parse stage, the system may offer a one-time, optional prompt for user preferences—such as themes to emphasize, tone, or terms to avoid. If ignored, the system proceeds with sensible defaults.
    
5. **Context Application**  
    Any user-provided context is held in-session and applied across relevant modules (Tailor, Finalize, Cover Letter). Once the workflow concludes, that context expires automatically.
    
6. **User-Led Termination**  
    The session ends when the user explicitly indicates completion or closes the chat. The system does not automatically persist or reinitialize context beyond this point.