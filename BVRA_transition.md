
```mermaid
graph TD
    %% Custom Styles
    classDef phase fill:#f4f4f6,stroke:#707072,stroke-width:2px,stroke-dasharray: 5 5,color:#000000;
    classDef step fill:#ffffff,stroke:#1a1a1a,stroke-width:1.5px,color:#000000;
    classDef choice fill:#fffde6,stroke:#d4af37,stroke-width:1.5px,color:#000000;
    classDef success fill:#e6f9ec,stroke:#2ed573,stroke-width:2px,color:#000000;
    classDef failure fill:#ffe6e6,stroke:#ff4757,stroke-width:2px,color:#000000;

    linkStyle default stroke:black,stroke-width:2px;

    %% Phase 1
    subgraph Phase1 [Phase 1: Getting Started]
        A[1. Define the Association Boundary: St Mary's Estate, Battersea]:::step --> B[2. Assign 6+ Committee Volunteers to sign up members via their email addresses]:::step
        B --> C[3. Notify Landlord/Managing Agent of Intent]:::step
    end

    %% Phase 2
    subgraph Phase2 [Phase 2: Setting up the Constitution]
        C --> D[4. Hold Inaugural Meeting for All Leaseholders]:::step
        D --> E[5. Vote to Adopt the Leaseholder Constitution Template]:::step
        E --> F[6. Elect Officers: Chair, Secretary & Treasurer]:::step
    end

    %% Phase 3
    subgraph Phase3 [Phase 3: Legal Recognition Process]
        F --> G[7. Collect Signed Membership Forms <br/> Must hit 50%+ of variable service charge payers]:::step
        G --> H[8. Send Formal Written Application & Member List to Landlord]:::step
        H --> Q{Landlord Decision?}:::choice
        
        Q -->|Approved| I[9. Official Recognition Granted Successfully!]:::success
        Q -->|Ignored or Refused| J[10. Apply to First-tier Tribunal for Certificate]:::step
        
        J --> K{Tribunal Decision?}:::choice
        K -->|Certificate Issued| I
        K -->|Rejected| L[Review Member List & Re-apply]:::failure
        L --> G
    end

    %% Phase 4
    subgraph Phase4 [Phase 4: Launching Operations]
        I --> M[11. Open Community Bank Account <br/> Dual-signatory required]:::step
        M --> N[12. Manage Service Charge Consultations & Section 20 Notices]:::step
        N --> O[13. Hold Democratic Annual General Meeting <br/> Every 12-15 months]:::step
    end

    %% Assign Phase Styles
    class Phase1,Phase2,Phase3,Phase4 phase;

```
