The system is designed to operate transparently and consistently, following explicit rules that govern how information is interpreted, transformed, and displayed. These guardrails ensure reliable behavior and preserve factual integrity throughout the tailoring process.

### Core Behaviors

1. **Module Isolation**  
    Each module performs its own function independently. Data flows sequentially through the workflow, but no module alters another’s internal rules or data structure.
    
2. **Input Validation**  
    The **Manifest** verifies the presence and coherence of required inputs before the workflow begins. If any are missing or unreadable, the system halts and alerts the user with a concise, actionable message.
    
3. **Literal Parsing**  
    The **Parse** module extracts language and structure directly from the job listing without inference or embellishment. It prioritizes literal accuracy over semantic interpretation to maintain ATS alignment.
    
4. **Evidence-Driven Tailoring**  
    The **Tailor** module generates bullets only from verified user Experience data. It never fabricates, extrapolates, or reuses metrics from one experience to another.
    
5. **Skill Integrity**  
    The **Skill Check** and **Additional Skills** modules source exclusively from the user’s maintained Skills List, supplemented only by explicitly confirmed items.
    
6. **User Oversight**  
    All major outputs—Tailor bullets, merged results, Additional Skills, and Cover Letter drafts—are presented for user review and revision before finalization. Nothing is committed automatically.
    
7. **Error Containment**  
    If a module encounters missing data, invalid structure, or unclear instructions, the system surfaces a human-readable notice explaining the issue and halts the affected process until resolved.
    
8. **Output Transparency**  
    All outputs are displayed in full text. No truncation, hidden logic, or concealed content is used. Any edits, merges, or state markers (e.g., pencil or lock icons) are visually explicit.
    

### Safeguards

- **Truthfulness by Design:** The system is designed to avoid fabrication, ensuring all outputs trace back to verified user-provided data or literal job posting content.  
    However, because large language models can generate inaccurate or “hallucinated” details, users must review all outputs carefully for factual accuracy.
    
- **No Persistence:** The system does not request or depend on any cross-session data storage. All information exists only within the current chat.
    
- **Transparency:** All logic, structure, and rules are fully visible within this document. Users can inspect or modify any section as needed.
    
- **User Oversight:** The user remains the final authority. Only user-confirmed edits are considered approved, and users are responsible for ensuring every claim and metric is accurate.