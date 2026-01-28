/small-v3
├── .vscode/                # VS Code debugging settings (keep existing)
├── resources/              # Icons, media for the Marketplace page
├── src/
│   ├── extension/          # CONTEXT: The "Backend" (Runs in VS Code Node.js env)
│   │   ├── commands/       # Implementation of commands (eOBs: "small.openGraph")
│   │   ├── panels/         # Logic to spawn/manage the WebviewPanel
│   │   ├── extension.ts    # Entry point (activate/deactivate)
│   │   └── utils/          # FS helpers, path resolution
│   │
│   ├── webview/            # CONTEXT: The "Frontend" (Runs in the Browser Sandbox)
│   │   ├── components/     # React Components (Graph, Nodes, Controls)
│   │   ├── nodes/          # Custom React Flow Node definitions
│   │   ├── hooks/          # React hooks (e.g., useMessageListener)
│   │   ├── styles/         # CSS/Tailwind files
│   │   └── index.tsx       # Webview entry point (Mounts React)
│   │
│   ├── core/               # CONTEXT: The "Brain" (Pure Logic, No UI)
│   │   ├── parser/         # AST Parsing Logic (Code -> Graph JSON)
│   │   ├── generator/      # Graph -> Code Logic (AI application)
│   │   └── analyzer.ts     # Static analysis helpers
│   │
│   └── shared/             # CONTEXT: The "Contract" (Shared Types)
│       ├── types.ts        # Shared interfaces (e.g., NodeData, GraphMessage)
│       └── events.ts       # Message passing event names
│
├── package.json            # The Master Manifest
├── tsconfig.json           # Base TS Config
├── webpack.config.js       # (CRITICAL) Bundles Extension and Webview separately
└── README.md