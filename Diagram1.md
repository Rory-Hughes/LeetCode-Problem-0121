graph LR
    subgraph Modifiers
        M1["public"]
        M2["private"]
        M3["protected"]
        M4["internal"]
        M5["protected internal"]
        M6["private protected"]
        M7["file (type-only)"]
    end

    subgraph Contexts
        C1["Containing Type & Nested Types"]
        C2["Derived — Same Assembly"]
        C3["Derived — Other Assembly"]
        C4["Same Assembly — Non-derived"]
        C5["Other Assembly — Non-derived"]
        C6["Same File — Other Types (type-level)"]
    end

    %% public: accessible everywhere
    M1 -->|accessible| C1
    M1 -->|accessible| C2
    M1 -->|accessible| C3
    M1 -->|accessible| C4
    M1 -->|accessible| C5
    M1 -->|accessible| C6

    %% private: only containing type and nested types
    M2 -->|accessible| C1
    M2 -.->|not accessible| C2
    M2 -.->|not accessible| C3
    M2 -.->|not accessible| C4
    M2 -.->|not accessible| C5
    M2 -.->|not accessible| C6

    %% protected: containing type + derived (any assembly)
    M3 -->|accessible| C1
    M3 -->|accessible| C2
    M3 -->|accessible| C3
    M3 -.->|not accessible| C4
    M3 -.->|not accessible| C5
    M3 -.->|not applicable (type-level only)| C6

    %% internal: same assembly only
    M4 -->|accessible| C1
    M4 -->|accessible| C2
    M4 -.->|not accessible| C3
    M4 -->|accessible| C4
    M4 -.->|not accessible| C5
    M4 -.->|not applicable (type-level only)| C6

    %% protected internal: OR — derived anywhere OR same assembly
    M5 -->|accessible| C1
    M5 -->|accessible| C2
    M5 -->|accessible| C3
    M5 -->|accessible| C4
    M5 -.->|not accessible| C5
    M5 -.->|not applicable (type-level only)| C6

    %% private protected: AND — derived AND same assembly
    M6 -->|accessible| C1
    M6 -->|accessible| C2
    M6 -.->|not accessible| C3
    M6 -.->|not accessible| C4
    M6 -.->|not accessible| C5
    M6 -.->|not applicable (type-level only)| C6

    %% file: type limited to same source file
    M7 -.->|not applicable to members| C1
    M7 -.->|not applicable to members| C2
    M7 -.->|not applicable to members| C3
    M7 -.->|not applicable to members| C4
    M7 -.->|not applicable to members| C5
    M7 -->|accessible (types in same file)| C6
