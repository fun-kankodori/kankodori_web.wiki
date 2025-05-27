flowchart TB
    %% Client Browser
    Browser["User Browser"]:::browser

    %% Server/Edge Runtime
    subgraph "Next.js Server / Edge Runtime"
        Server["SSR/SSG Renderer"]:::server
        NextConfig["next.config.ts"]:::config
        ESLint["eslint.config.mjs"]:::config
        PostCSS["postcss.config.mjs"]:::config
    end

    %% React UI Layer
    subgraph "React UI Layer"
        Layout["App Layout"]:::ui
        Page["Page Entry"]:::ui
        AppComp["TouristSpotApp"]:::ui
        Header["Header"]:::ui
        SearchCard["SearchCard"]:::ui
        SearchResults["SearchResults"]:::ui
        subgraph "Dialogs"
            AddDialog["AddPlaceDialog"]:::ui
            ImageDialog["ImageDialog"]:::ui
            RuleDialog["RuleDialog"]:::ui
        end
    end

    %% State Management
    subgraph "State Management Layer"
        AppState["useAppState"]:::state
    end

    %% API Layer
    subgraph "API Layer"
        UseApi["useApi"]:::api
    end

    %% External Services
    subgraph "External Services"
        ExternalAPI["Tourist-Spot API"]:::external
        FontService["Font Provider (next/font)"]:::external
    end

    %% Static Assets
    subgraph "Static Assets"
        Public["public/"]:::external
    end

    %% Shared Modules
    subgraph "Shared Modules"
        Constants["Constants"]:::state
        Types["Type Definitions"]:::state
    end

    %% Connections
    Browser -->|Initial Page Request| Server
    Server -->|Serves HTML/CSS/JS| Browser
    Browser -->|Hydrates UI| Layout

    Layout --> Page
    Page --> AppComp
    AppComp --> Header
    AppComp --> SearchCard
    AppComp --> SearchResults
    AppComp --> AddDialog
    AppComp --> ImageDialog
    AppComp --> RuleDialog

    AppComp -->|uses| AppState
    AppState -->|manages state| AppComp

    AppComp -->|fetches data via| UseApi
    UseApi -->|HTTP requests| ExternalAPI

    Browser -->|requests fonts| FontService
    Browser -->|loads assets| Public

    AppComp --> Constants
    AppComp --> Types
    AppState --> Types
    UseApi --> Types
    UseApi --> Constants

    %% Click Events
    click Layout "https://github.com/fun-kankodori/kankodori_web/blob/main/src/app/layout.tsx"
    click Page "https://github.com/fun-kankodori/kankodori_web/blob/main/src/app/page.tsx"
    click AppComp "https://github.com/fun-kankodori/kankodori_web/blob/main/src/components/TouristSpotApp.tsx"
    click Header "https://github.com/fun-kankodori/kankodori_web/blob/main/src/components/Header.tsx"
    click SearchCard "https://github.com/fun-kankodori/kankodori_web/blob/main/src/components/SearchCard.tsx"
    click SearchResults "https://github.com/fun-kankodori/kankodori_web/blob/main/src/components/SearchResults.tsx"
    click AddDialog "https://github.com/fun-kankodori/kankodori_web/blob/main/src/components/dialogs/AddPlaceDialog.tsx"
    click ImageDialog "https://github.com/fun-kankodori/kankodori_web/blob/main/src/components/dialogs/ImageDialog.tsx"
    click RuleDialog "https://github.com/fun-kankodori/kankodori_web/blob/main/src/components/dialogs/RuleDialog.tsx"
    click AppState "https://github.com/fun-kankodori/kankodori_web/blob/main/src/hooks/useAppState.ts"
    click UseApi "https://github.com/fun-kankodori/kankodori_web/blob/main/src/hooks/useApi.ts"
    click Constants "https://github.com/fun-kankodori/kankodori_web/blob/main/src/constants/index.ts"
    click Types "https://github.com/fun-kankodori/kankodori_web/blob/main/src/types/index.ts"
    click Public "https://github.com/fun-kankodori/kankodori_web/tree/main/public/"
    click NextConfig "https://github.com/fun-kankodori/kankodori_web/blob/main/next.config.ts"
    click ESLint "https://github.com/fun-kankodori/kankodori_web/blob/main/eslint.config.mjs"
    click PostCSS "https://github.com/fun-kankodori/kankodori_web/blob/main/postcss.config.mjs"

    %% Styles
    classDef browser fill:#bbdefb,stroke:#0d47a1,color:#0d47a1
    classDef server fill:#c8e6c9,stroke:#1b5e20,color:#1b5e20
    classDef ui fill:#e3f2fd,stroke:#0d47a1,color:#0d47a1
    classDef state fill:#fff9c4,stroke:#f57f17,color:#f57f17
    classDef api fill:#ffe0b2,stroke:#e65100,color:#e65100
    classDef external fill:#eeeeee,stroke:#616161,color:#424242
    classDef config fill:#f3e5f5,stroke:#6a1b9a,color:#4a148c