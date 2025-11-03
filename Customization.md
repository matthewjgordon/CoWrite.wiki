Users are encouraged to modify the system to fit their own workflows, but should do so thoughtfully and within the system’s logical framework.

### Safe Areas for Modification

- **User-Info.md** Freely edit Core Experience, Additional Skills, and User Info to reflect your own data.
    
- **Workflow Order:** Advanced users may reorder modules (e.g., moving Additional Skills earlier) as long as dependencies remain intact.
    

### Areas to Avoid Modifying

- **Core Parsing Rules:** Changes here may break keyword extraction and ATS logic.
    
- **Tailor Constraints:** These rules ensure factual consistency; altering them may lead to unverifiable claims.
    
- **Manifest Validation:** This section ensures all required inputs are present. Modifying it risks workflow instability.
    

### Extending the System

New modules can be added using the existing format:

1. Start with a `# Module – [Name]` header.
    
2. Include subsections for **Directive**, **Inputs**, **Rules**, and **Outputs**.
    
3. Reference upstream and downstream dependencies.  
    The modular design ensures the system will continue to function even as new components are added or replaced.