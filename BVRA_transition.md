``` mermaid
%%{init: {
  'theme': 'base',
  'flowchart': {
    'diagramPadding': 10,
    'nodeSpacing': 20,
    'rankSpacing': 30,
    'curve': 'basis'
  }
}}%%
graph LR
    %% Custom Styles
    classDef phase fill:#f4f4f6,stroke:#707072,stroke-width:2px,stroke-dasharray: 5 5,color:#000000;
    classDef step fill:#ffffff,stroke:#1a1a1a,stroke-width:1.5px,color:#000000;
    classDef choice fill:#fffde6,stroke:#d4af37,stroke-width:1.5px,color:#000000;
    classDef success fill:#e6f9ec,stroke:#2ed573,stroke-width:2px,color:#000000;
    classDef failure fill:#ffe6e6,stroke:#ff4757,stroke-width:2px,color:#000000;

    linkStyle default stroke:black,stroke-width:2px;

    %% Phase 1
    subgraph Phase1 [Phase 1: Getting Started]
        A[1. Define Boundary:<br/>St Mary's Estate, Battersea]:::step --> B[2. Assign 6+ Volunteers<br/>to sign up members via email]:::step
        B --> C[3. Notify Landlord/<br/>Managing Agent of Intent]:::step
    end

    %% Phase 2
    subgraph Phase2 [Phase 2: Setting up Constitution]
        D[4. Hold Inaugural Meeting<br/>for All Leaseholders]:::step --> E[5. Vote to Adopt<br/>Constitution Template]:::step
        E --> F[6. Elect Officers:<br/>Chair, Secretary & Treasurer]:::step
    end

    %% Phase 3
    subgraph Phase3 [Phase 3: Legal Recognition]
        G[7. Collect Membership Forms<br/>Target: 50%+ of service charge payers]:::step --> H[8. Send Application &<br/>Member List to Landlord]:::step
        H --> Q{Landlord<br/>Decision?}:::choice
        
        Q -->|Approved| I[9. Official Recognition<br/>Granted Successfully!]:::success
        Q -->|Ignored / Refused| J[10. Apply to First-tier<br/>Tribunal for Certificate]:::step
        
        J --> K{Tribunal<br/>Decision?}:::choice
        K -->|Issued| I
        K -->|Rejected| L[Review Member List<br/>& Re-apply]:::failure
        L --> G
    end

    %% Phase 4
    subgraph Phase4 [Phase 4: Launching Operations]
        M[11. Open Community Bank Account<br/>Dual-signatory required]:::step --> N[12. Manage Service Charge<br/>Consultations & Sec 20 Notices]:::step
        N --> O[13. Hold Democratic AGM<br/>Every 12-15 months]:::step
    end

    %% Structural Links to Stack the Subgraphs Vertically
    Phase1 --> Phase2
    Phase2 --> Phase3
    Phase3 --> Phase4

    %% Logical Flow Links Between Phases
    C -. Flow .-> D
    F -. Flow .-> G
    I -. Flow .-> M

    %% Assign Phase Styles
    class Phase1,Phase2,Phase3,Phase4 phase;

    end

    %% Assign Phase Styles
    class Phase1,Phase2,Phase3,Phase4 phase;
```
