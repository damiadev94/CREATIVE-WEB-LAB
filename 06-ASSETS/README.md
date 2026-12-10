# Shared Assets

Store reusable assets here only when their license or usage rights permit it. Keep project-specific assets inside the relevant project repository.

Never commit secrets, credentials, or private client materials to this repository.

## Asset registry

Every asset stored here must have a corresponding entry in a registry file. Use the template at `00-SYSTEM/templates/asset-registry-template.md` to create a registry for each project, or maintain a global registry here for shared assets:

```
06-ASSETS/
└── ASSET-REGISTRY.md   ← global registry for shared assets
```

For each asset, record: Asset ID, filename, type, source URL, author/creator, license, attribution requirements, commercial use permission, modification permission, and acquisition date.

## Maintaining the registry

- Add a registry entry before using any asset in a project.
- Verify the license for commercial use before publication.
- If attribution is required, record exactly what text must appear and where.
- When an asset is no longer used anywhere, mark it as unused in the registry — do not delete the entry.

## Directory structure

- `3d-models/`: 3D models, scenes, and environments.
- `backgrounds/`: background textures, patterns, and images.
- `fonts/`: font files with verified licensing.
- `icons/`: icon sets and individual icons.
- `stock-resources/`: licensed stock photography and illustrations.
- `textures/`: surface textures and material references.
- `video/`: background video and footage.
