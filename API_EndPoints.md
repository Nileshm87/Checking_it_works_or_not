# API Endpoints Documentation

**Base URL**: `http://localhost:3000`

## Authentication
- **POST /api/register**
  - Description: Register a new user.
  - Body: `{ username, password }`
- **POST /api/login**
  - Description: Login and receive a JWT token.
  - Body: `{ username, password }`
  - Response: `{ token, username }`

> [!NOTE]
> For protected routes, include the JWT token in the header: `Authorization: Bearer <your_token>`

## Sections
- **GET /api/sections**
  - Description: List all top-level sections.
- **POST /api/sections**
  - Description: Create a new section.
  - Auth: Required
  - Body: `{ name, description }`
- **PUT /api/sections/:id**
  - Description: Update a section.
  - Auth: Required
  - Body: `{ name, description }`
- **DELETE /api/sections/:id**
  - Description: Delete a section and all its contents.
  - Auth: Required

## Folders (Nested)
- **GET /api/folders/:sectionId**
  - Description: List folders within a section or parent folder.
  - Query: `?parentFolderId=UUID` (Optional)
- **POST /api/folders**
  - Description: Create a new folder.
  - Auth: Required
  - Body: `{ name, sectionId, parentFolderId }`
- **PUT /api/folders/:id**
  - Description: Rename a folder.
  - Auth: Required
  - Body: `{ name }`
- **DELETE /api/folders/:id**
  - Description: Delete a folder and its contents.
  - Auth: Required

## Documents
- **GET /api/documents/:sectionId**
  - Description: List documents in a section or folder.
  - Query: `?folderId=UUID` (Optional)
- **POST /api/documents**
  - Description: Upload one or more documents.
  - Auth: Required
  - Type: `multipart/form-data`
  - Fields: `file`, `sectionId`, `folderId`, `name`
- **PUT /api/documents/:id**
  - Description: Rename a document.
  - Auth: Required
  - Body: `{ name }`
- **DELETE /api/documents/:id**
  - Description: Delete a document.
  - Auth: Required

## Downloads
- **GET /api/download/:id**
  - Description: Download a specific document.
