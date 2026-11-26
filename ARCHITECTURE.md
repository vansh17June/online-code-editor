# Orbit Editor — Architecture Diagram

Orbit is a browser-based IDE built on **Next.js 16 (App Router)**, **React 19**, **Prisma + MongoDB**, **NextAuth.js v5**, **Monaco Editor**, **Zustand**, **JDoodle**, and **Groq (Vercel AI SDK)**.

> [!NOTE]
> All nodes, API endpoints, server actions, hooks, and external integrations below reflect the actual implementation in this repository.

---

## 1. High-Level System Architecture

```mermaid
flowchart TD
    subgraph Client["Client Browser (React 19 + Next.js App Router)"]
        RootProviders["RootLayout - SessionProvider, ThemeProvider, Toaster"]
        LandingUI["Landing Page / (Header, Hero, Footer)"]
        SignInUI["Sign-In /auth/sign-in (SignInFormClient)"]
        DashboardUI["Dashboard /dashboard (Sidebar, ProjectTable, AddNew, AddRepo)"]
        PlaygroundUI["Playground IDE /playground/[id] (Explorer, Monaco, Terminal, ChatPanel)"]
        LocalStore["Browser localStorage (orbit-file-key cache)"]
    end

    subgraph EdgeGuard["Edge Guard & HTTP Headers"]
        NextHeaders["next.config.ts (COOP same-origin, COEP require-corp)"]
        ProxyGuard["proxy.ts + routes.ts (NextAuth Route Guard)"]
    end

    subgraph ServerLayer["Next.js Server Layer (App Router)"]
        AuthRoute["/api/auth/[...nextauth] (NextAuth Handlers)"]
        ChatRoute["POST /api/chat (Vercel AI SDK streamText)"]
        TemplateRoute["GET /api/template/[id] (Disk Template Scanner Fallback)"]
        AuthActions["modules/auth/actions (currentUser, getUserById)"]
        DashActions["modules/dashboard/actions (Playground CRUD, Star, executeCodeOnServer)"]
        RepoAction["modules/dashboard/actions/repo-clone (createPlaygroundFromGithub)"]
        PlayActions["modules/playground/actions (getPlaygroundById, saveUpdatedCode)"]
        CopilotAction["modules/playground/actions/copilot (getInlineCompletion)"]
    end

    subgraph DataLayer["Persistence Layer"]
        PrismaClient["lib/db.ts (PrismaClient Singleton)"]
        MongoDB[("MongoDB Database")]
    end

    subgraph ExternalServices["External APIs & Providers"]
        GoogleOAuth["Google OAuth 2.0"]
        GitHubOAuth["GitHub OAuth 2.0"]
        GitHubAPI["GitHub REST API (api.github.com)"]
        JDoodleAPI["JDoodle API (api.jdoodle.com/v1/execute)"]
        GroqAPI["Groq API (llama-3.3-70b & llama-3.1-8b)"]
    end

    Client --> NextHeaders
    NextHeaders --> ProxyGuard
    ProxyGuard --> LandingUI
    ProxyGuard --> SignInUI
    ProxyGuard --> DashboardUI
    ProxyGuard --> PlaygroundUI
    ProxyGuard --> AuthRoute

    SignInUI --> AuthRoute
    AuthRoute --> GoogleOAuth
    AuthRoute --> GitHubOAuth
    AuthRoute --> PrismaClient

    DashboardUI --> DashActions
    DashboardUI --> GitHubAPI
    DashboardUI --> RepoAction

    PlaygroundUI --> LocalStore
    PlaygroundUI --> PlayActions
    PlaygroundUI --> TemplateRoute
    PlaygroundUI --> DashActions
    PlaygroundUI --> CopilotAction
    PlaygroundUI --> ChatRoute
    PlaygroundUI --> GitHubAPI

    AuthActions --> PrismaClient
    DashActions --> PrismaClient
    RepoAction --> PrismaClient
    PlayActions --> PrismaClient
    TemplateRoute --> PrismaClient
    PrismaClient --> MongoDB

    DashActions --> JDoodleAPI
    CopilotAction --> GroqAPI
    ChatRoute --> GroqAPI
```

---

## 2. Playground IDE & State Architecture (`/playground/[id]`)

```mermaid
flowchart LR
    subgraph DataAndState["Hooks & Zustand Store"]
        UsePlayground["usePlayground Hook (loadPlayground, saveTemplateData)"]
        ZustandStore["useFileExplorerStore (templateData, openFiles, activeFileId)"]
    end

    subgraph LeftSidebar["Left Panel: File Explorer"]
        FileTree["TemplateFileTree (playground-explorer.tsx)"]
        TreeDialogs["CRUD Dialogs (New, Rename, Delete File/Folder)"]
    end

    subgraph CenterEditor["Center Panel: Tabbed Monaco Editor"]
        FileTabs["Open File Tabs (Tabs + Unsaved Dot)"]
        MonacoWrap["PlaygroundEditor (@monaco-editor/react, modern-dark)"]
        InlineProvider["InlineCompletionsProvider (1000ms debounce)"]
        BrowserCache["localStorage + GitHub Blob Lazy Fetch (atob)"]
    end

    subgraph RightPanel["Right Resizable Panel (Terminal / AI)"]
        TerminalPane["Terminal Pane (stdin textarea + execution output)"]
        ChatPane["ChatPanel (useChat + ReactMarkdown + Copy Code)"]
    end

    subgraph ServerEndpoints["Server Actions & API Routes"]
        SA_GetSave["getPlaygroundById & saveUpdatedCode"]
        API_Template["GET /api/template/[id]"]
        SA_Exec["executeCodeOnServer (JDoodle)"]
        SA_Copilot["getInlineCompletion (Groq 8B)"]
        API_Chat["POST /api/chat (Groq 70B)"]
    end

    UsePlayground --> SA_GetSave
    UsePlayground --> API_Template
    UsePlayground --> ZustandStore

    FileTree --> TreeDialogs
    FileTree --> ZustandStore
    ZustandStore -->|"Tree mutations persist immediately"| SA_GetSave

    ZustandStore --> FileTabs
    ZustandStore --> MonacoWrap
    MonacoWrap --> BrowserCache
    MonacoWrap --> InlineProvider
    InlineProvider --> SA_Copilot

    TerminalPane --> SA_Exec
    ChatPane --> API_Chat
```

> [!IMPORTANT]
> **Observed Persistence Detail:** Structural file-tree mutations (`handleAddFile`, `handleAddFolder`, `handleDelete*`, `handleRename*`) in [`modules/playground/hooks/useFileExplorer.tsx`](modules/playground/hooks/useFileExplorer.tsx) immediately invoke `saveTemplateData` -> `saveUpdatedCode` to upsert `TemplateFile` in MongoDB. Editor content edits update Zustand `openFiles` and sync to `localStorage` in [`modules/playground/components/playground-editor.tsx`](modules/playground/components/playground-editor.tsx), while `handleSave` in [`app/playground/[id]/page.tsx`](app/playground/%5Bid%5D/page.tsx#L159-L233) constructs `updatedTemplateData` and clears the `hasUnsavedChanges` flag in Zustand without calling `saveTemplateData`.

---

## 3. Database Schema (Prisma + MongoDB)

```mermaid
erDiagram
    User {
        string id PK
        string name
        string email UK
        datetime emailVerified
        string image
        enum role "ADMIN, USER, PREMIUM_USER"
        datetime createdAt
        datetime updatedAt
    }

    Account {
        string id PK
        string userId FK
        string type
        string provider
        string providerAccountId
        string refresh_token
        string access_token
        int expires_at
        string token_type
        string scope
        string id_token
        string session_state
    }

    Playground {
        string id PK
        string title
        string description
        enum template "CPP, C, JAVA, PYTHON, RUST, RUBY, JAVASCRIPT, TYPESCRIPT"
        string userId FK
        datetime createdAt
        datetime updatedAt
    }

    StarMark {
        string id PK
        string userId FK
        string playgroundId FK
        boolean isMarked
        datetime createdAt
        datetime updatedAt
    }

    TemplateFile {
        string id PK
        json content
        string playgroundId FK "unique"
        datetime createdAt
        datetime updatedAt
    }

    User ||--o{ Account : "has accounts"
    User ||--o{ Playground : "owns playgrounds"
    User ||--o{ StarMark : "stars"
    Playground ||--o{ StarMark : "starred by"
    Playground ||--o| TemplateFile : "stores file tree"
```

---

## 4. Core Runtime Flows

### 4A. Authentication & Route Guard Flow

```mermaid
sequenceDiagram
    actor User
    participant Proxy as Proxy Guard
    participant SignIn as Sign-In Page
    participant NextAuth as NextAuth API
    participant OAuth as OAuth Provider
    participant DB as MongoDB

    User->>Proxy: Request route e.g. /dashboard
    alt Route starts with /api/auth
        Proxy-->>NextAuth: Allow request through
    else Authenticated user on /auth/sign-in
        Proxy-->>User: Redirect to /
    else Unauthenticated user on protected route
        Proxy-->>SignIn: Redirect to /auth/sign-in
        User->>SignIn: Click Google or GitHub Sign-In
        SignIn->>NextAuth: Call signIn Server Action
        NextAuth->>OAuth: OAuth Authorization Redirect
        OAuth-->>NextAuth: OAuth Callback + Profile
        NextAuth->>DB: Upsert User and Account via PrismaAdapter
        NextAuth-->>User: Set JWT Session Cookie with id and role
    end
```

### 4B. GitHub Repository Import & Lazy File Loading

```mermaid
sequenceDiagram
    actor User
    participant Modal as AddRepo Modal
    participant GH as GitHub REST API
    participant Action as createPlaygroundFromGithub
    participant DB as MongoDB
    participant Editor as PlaygroundEditor

    User->>Modal: Paste public GitHub repo URL
    Modal->>GH: GET /repos/owner/repo
    GH-->>Modal: Repo metadata and primary language
    Modal->>GH: GET /repos/owner/repo/git/trees/branch
    GH-->>Modal: Recursive blob list filtered
    Modal->>Action: Create playground with file paths and blob URLs
    Action->>DB: Create Playground and TemplateFile JSON
    Action-->>Modal: Return playground.id
    Modal-->>User: Navigate to /playground/id
    User->>Editor: Open imported file from explorer
    Editor->>GH: Fetch file githubUrl blob
    GH-->>Editor: Base64 file content
    Editor->>Editor: Decode via atob, update state and localStorage
```

### 4C. Code Execution & Dual AI Pipelines

```mermaid
sequenceDiagram
    actor User
    participant Editor as PlaygroundEditor
    participant Copilot as getInlineCompletion Action
    participant ChatUI as ChatPanel
    participant ChatAPI as Chat API Route
    participant ExecAction as executeCodeOnServer
    participant Groq as Groq Cloud API
    participant JDoodle as JDoodle API

    par Inline AI Autocomplete
        User->>Editor: Pause typing 1000ms debounce
        Editor->>Copilot: Send codeBeforeCursor and language
        Copilot->>Groq: generateText with llama-3.1-8b-instant
        Groq-->>Copilot: Raw completion text
        Copilot-->>Editor: Render ghost text inline suggestion
    and Conversational AI Assistant
        User->>ChatUI: Submit prompt
        ChatUI->>ChatAPI: POST /api/chat with messages, code, language
        ChatAPI->>Groq: streamText with llama-3.3-70b-versatile
        Groq-->>ChatAPI: Token stream
        ChatAPI-->>ChatUI: Stream UI message response
    and Remote Code Execution
        User->>Editor: Click Run with optional stdin
        Editor->>ExecAction: Send content, fileExtension, stdin
        ExecAction->>JDoodle: POST /v1/execute
        JDoodle-->>ExecAction: Execution output or error
        ExecAction-->>Editor: Display output in Terminal Pane
    end
```

---

## 5. Module & File Inventory

| Layer | Responsibility | Key Files |
| :--- | :--- | :--- |
| **App Shell & Config** | Global providers, security headers (`COOP`/`COEP`), edge route guard | [`app/layout.tsx`](app/layout.tsx), [`next.config.ts`](next.config.ts), [`proxy.ts`](proxy.ts), [`routes.ts`](routes.ts) |
| **Auth** | NextAuth v5 (GitHub & Google OAuth), JWT session with `id`/`role`, Prisma adapter | [`auth.ts`](auth.ts), [`auth.config.ts`](auth.config.ts), [`next-auth.d.ts`](next-auth.d.ts), [`modules/auth/actions/index.ts`](modules/auth/actions/index.ts), [`modules/auth/components/sign-in-form-client.tsx`](modules/auth/components/sign-in-form-client.tsx) |
| **Landing & Chrome** | Marketing landing page, top navigation header, footer | [`app/(root)/page.tsx`](app/%28root%29/page.tsx), [`modules/home/header.tsx`](modules/home/header.tsx), [`modules/home/footer.tsx`](modules/home/footer.tsx) |
| **Dashboard** | Playground CRUD, starring, template picker, GitHub repo import | [`app/dashboard/page.tsx`](app/dashboard/page.tsx), [`modules/dashboard/actions/index.ts`](modules/dashboard/actions/index.ts), [`modules/dashboard/actions/repo-clone.ts`](modules/dashboard/actions/repo-clone.ts), [`modules/dashboard/components/add-repo.tsx`](modules/dashboard/components/add-repo.tsx), [`modules/dashboard/components/template-selecting-modal.tsx`](modules/dashboard/components/template-selecting-modal.tsx), [`modules/dashboard/components/project-table.tsx`](modules/dashboard/components/project-table.tsx) |
| **Playground IDE** | Multi-tab workspace, file tree CRUD, Monaco editor, Terminal & AI Chat | [`app/playground/[id]/page.tsx`](app/playground/%5Bid%5D/page.tsx), [`modules/playground/hooks/usePlayground.tsx`](modules/playground/hooks/usePlayground.tsx), [`modules/playground/hooks/useFileExplorer.tsx`](modules/playground/hooks/useFileExplorer.tsx), [`modules/playground/components/playground-editor.tsx`](modules/playground/components/playground-editor.tsx), [`modules/playground/components/playground-explorer.tsx`](modules/playground/components/playground-explorer.tsx), [`modules/playground/components/chat-panel.tsx`](modules/playground/components/chat-panel.tsx) |
| **API Routes & AI** | NextAuth handler, streaming Groq chat, template fallback scanner, inline Copilot | [`app/api/chat/route.ts`](app/api/chat/route.ts), [`app/api/template/[id]/route.ts`](app/api/template/%5Bid%5D/route.ts), [`modules/playground/actions/copilot.ts`](modules/playground/actions/copilot.ts) |
| **Database & Utilities** | Prisma client singleton, MongoDB schema, starter templates, tree/path utilities | [`lib/db.ts`](lib/db.ts), [`prisma/schema.prisma`](prisma/schema.prisma), [`code-starters/index.ts`](code-starters/index.ts), [`lib/template.ts`](lib/template.ts), [`modules/playground/lib/path-to-json.ts`](modules/playground/lib/path-to-json.ts), [`modules/playground/lib/editor-config.ts`](modules/playground/lib/editor-config.ts) |

> [!WARNING]
> **Observed Inactive / Partial Wiring in Codebase:**
> - **Unused Packages:** `@xterm/xterm` and `@ai-sdk/google` are listed in [`package.json`](package.json), while the active terminal uses a `textarea` + `div` backed by JDoodle and active AI uses `@ai-sdk/groq`.
> - **Template Directory Fallback:** [`lib/template.ts`](lib/template.ts) maps keys like `REACT`, `NEXTJS`, `ANGULAR`, etc. to `/code-starters/...` directories used by [`app/api/template/[id]/route.ts`](app/api/template/%5Bid%5D/route.ts), whereas `code-starters/` currently only contains [`code-starters/index.ts`](code-starters/index.ts) (active creation uses inline `starterTemplates` in [`modules/dashboard/actions/index.ts`](modules/dashboard/actions/index.ts)).
> - **Public Routes Config:** `publicRoutes` in [`routes.ts`](routes.ts) is currently `[]`, meaning [`proxy.ts`](proxy.ts) redirects unauthenticated requests (including `/`) to `/auth/sign-in`.
