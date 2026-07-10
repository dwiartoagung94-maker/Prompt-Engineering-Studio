# FOLDER_STRUCTURE.md

## Prompt Engineering Studio (PES)

Versi : 0.1 Foundation

---

# Tujuan

Dokumen ini menjelaskan struktur folder resmi Prompt Engineering Studio (PES).

Seluruh developer dan AI wajib mengikuti struktur ini.

---

# Root Structure

```text
Prompt-Engineering-Studio/
│
├── AI_CONTEXT/
├── docs/
├── blueprints/
├── src/
├── tests/
├── scripts/
├── tools/
├── assets/
│
├── appsscript.json
├── package.json
├── README.md
├── LICENSE
├── CHANGELOG.md
└── .gitignore
```

---

# src/

```text
src/
│
├── platform/
├── engines/
├── workspaces/
├── services/
├── repositories/
├── adapters/
├── shared/
├── config/
└── data/
```

---

# platform/

```text
platform/
│
├── bootstrap/
├── core/
├── framework/
├── registry/
├── routing/
├── events/
├── security/
└── sdk/
```

---

# engines/

```text
engines/
│
├── ai-engine/
├── auth-engine/
├── builder-engine/
├── creative-engine/
├── export-engine/
├── license-engine/
├── notification-engine/
├── project-engine/
├── storage-engine/
└── workflow-engine/
```

---

# workspaces/

```text
workspaces/
│
├── dashboard/
├── prompt-studio/
├── seo-studio/
├── creative-studio/
├── website-studio/
├── landingpage-studio/
├── app-builder/
├── automation-studio/
├── project-studio/
└── marketplace/
```

---

# Naming Convention

Folder menggunakan format:

kebab-case

Contoh:

```text
project-engine
creative-studio
landingpage-studio
```

---

# Rules

- Jangan membuat folder baru tanpa persetujuan arsitektur.
- Semua Workspace berada di folder `workspaces/`.
- Semua Engine berada di folder `engines/`.
- Semua kode inti framework berada di folder `platform/`.
- Folder harus memiliki satu tanggung jawab (Single Responsibility).
- Hindari duplikasi struktur.

---

Status

Approved

Version

1.0