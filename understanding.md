# Care Scribe FE - Codebase Understanding

## Overview

**Care Scribe** is an AI-powered clinical documentation micro-frontend plugin for the CARE healthcare system. It enables clinicians to capture audio recordings and documents during patient encounters, then uses AI models (GPT-4, GPT-5.1, Gemini 3) to generate structured FHIR-compliant clinical data.

---

## Tech Stack

| Category | Technologies |
|----------|-------------|
| **Framework** | React 19.1.0, TypeScript 5.8 |
| **Build Tool** | Vite 6.2 with Module Federation |
| **Styling** | Tailwind CSS 4.1, Radix UI components |
| **State Management** | React Query, localStorage hooks, useState |
| **Validation** | Zod schemas |
| **Routing** | Raviger |
| **i18n** | react-i18next |

---

## Project Structure

```
care_scribe_fe/
├── src/
│   ├── components/              # UI Components
│   │   ├── ui/                  # Radix UI-based primitives (button, dialog, select, etc.)
│   │   ├── Controller.tsx       # Main scribe workflow orchestrator
│   │   ├── ScribeButton.tsx     # Draggable floating action button
│   │   ├── Review.tsx           # AI response review interface
│   │   ├── FileUpload.tsx       # Document upload component
│   │   ├── Feedback.tsx         # User feedback form
│   │   ├── QuotaSheet.tsx       # Quota display modal
│   │   └── History.tsx          # Session history component
│   │
│   ├── pages/                   # Full page components
│   │   ├── Benchmark.tsx        # AI model benchmarking
│   │   ├── HistoryList.tsx      # Scribe session history
│   │   ├── HistoryDetails.tsx   # Individual session details
│   │   ├── Quotas.tsx           # Admin quota management
│   │   └── Usage.tsx            # Quota usage statistics
│   │
│   ├── hooks/                   # Custom React hooks
│   │   ├── useSegmentedRecorder.ts  # Audio recording with segmentation
│   │   ├── useQuota.ts              # Quota management
│   │   ├── useStorage.ts            # Persistent localStorage state
│   │   ├── useAuthUser.ts           # Current user authentication
│   │   ├── useTimer.ts              # Recording timer
│   │   └── useMicrophone.ts         # Microphone device selection
│   │
│   ├── utils/
│   │   ├── api.ts               # API client with all endpoints
│   │   ├── structures/          # FHIR data structures (Zod schemas)
│   │   │   ├── Diagnosis.ts
│   │   │   ├── MedicationRequest.ts
│   │   │   ├── MedicationStatement.ts
│   │   │   ├── AllergyIntolerance.ts
│   │   │   ├── Encounter.ts
│   │   │   ├── Symptoms.ts
│   │   │   └── TimeOfDeath.ts
│   │   ├── response-utils.ts    # AI response processing
│   │   ├── field-utils.ts       # Form field hydration
│   │   ├── upload-utils.ts      # File upload logic
│   │   └── constants.ts         # AI models, medication timing, enums
│   │
│   ├── App.tsx                  # Root application component
│   ├── manifest.tsx             # Micro-frontend manifest (routes, components)
│   ├── providers.tsx            # React Query + context providers
│   ├── types.ts                 # TypeScript type definitions
│   └── main.tsx                 # Entry point
│
├── vite.config.ts               # Vite + Module Federation config
├── tsconfig.json                # TypeScript configuration
└── package.json                 # Dependencies
```

---

## Core Features

### 1. Voice Recording & Transcription
- **Component:** `useSegmentedRecorder.ts`, `ScribeButton.tsx`
- Captures audio via MediaRecorder API
- Segments audio files to handle large recordings (>20MB)
- Keyboard shortcut: Press `X` to toggle recording

### 2. Document Upload
- **Component:** `FileUpload.tsx`
- Drag-and-drop or click to upload
- Supports JPEG/PNG images
- OCR processing by AI backend

### 3. AI-Powered Data Extraction
- **Component:** `Controller.tsx`
- Sends audio/documents to AI models
- Supported models: GPT-4o, GPT-4.1, GPT-5.1, Gemini 2.0 Flash, Gemini 3.0 Pro
- Returns structured FHIR-compliant clinical data

### 4. Review Interface
- **Component:** `Review.tsx`
- Field-by-field review of AI suggestions
- Keyboard navigation (↑↓ arrows, Enter to accept)
- Highlighting of changed fields
- Manual editing capability

### 5. Quota Management
- **Components:** `Quotas.tsx`, `QuotaSheet.tsx`, `useQuota.ts`
- Track token usage per user/facility
- Admin panel for quota allocation
- Terms & Conditions acceptance flow

### 6. History Tracking
- **Components:** `HistoryList.tsx`, `HistoryDetails.tsx`
- View past scribe sessions
- Token usage and cost tracking
- Full transcript and response details

### 7. Benchmarking
- **Component:** `Benchmark.tsx`
- Compare AI model performance
- Measure latency, accuracy, cost
- Developer mode feature

---

## Data Structures (FHIR-based)

All structures use Zod schemas for validation and include:
- `toolStructure`: Zod schema definition
- `deserialize()`: Convert AI response to FHIR format
- `toPrompt()`: Human-readable display format

| Structure | Purpose |
|-----------|---------|
| **Diagnosis** | Medical conditions with severity, onset, verification status |
| **MedicationRequest** | New prescriptions with dosage, frequency, route |
| **MedicationStatement** | Medication history |
| **AllergyIntolerance** | Patient allergies with severity |
| **Encounter** | Visit/encounter information |
| **Symptoms** | Chief complaints |
| **TimeOfDeath** | Mortality records |

---

## API Endpoints

Base URL: `/api/care_scribe/`

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/scribe/` | POST | Create new scribe session |
| `/scribe/{id}/` | GET | Fetch scribe details |
| `/scribe/{id}/` | PUT | Update scribe with AI response |
| `/scribe/` | GET | List scribe history |
| `/scribe_file/` | POST | Get signed URL for file upload |
| `/quota/` | GET/POST | Quota CRUD operations |
| `/quota/my-quota/` | GET | Current user's quota |
| `/quota/{id}/accept-tnc/` | POST | Accept Terms & Conditions |

**External API:**
| Endpoint | Purpose |
|----------|---------|
| `/api/v1/valueset/{system}/expand/` | Search medical codes (ICD, SNOMED, etc.) |
| `/api/v1/users/me/` | Get current authenticated user |
| `/api/v1/facility/` | List permitted facilities |

---

## Authentication

- **Method:** Bearer token (JWT)
- **Storage:** `localStorage.care_access_token`
- **Injection:** All API calls include `Authorization: Bearer {token}` header
- Token is set by the parent CARE application

---

## State Management

### 1. React Query (Server State)
```typescript
const quotaQuery = useQuery({
  queryKey: ["my-quota", facilityId],
  queryFn: () => API.quotas.myQuota(facilityId)
});
```

### 2. useStorage Hook (Persistent State)
```typescript
const [microphone, setMicrophone] = useStorage("scribe-microphone");
const [position, setPosition] = useStorage("scribe-controller-position");
```

### 3. Component State (Transient)
```typescript
const [status, setStatus] = useState<ScribeStatus>("IDLE");
const [transcript, setTranscript] = useState<string>();
```

---

## Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    Scribe Workflow                               │
└─────────────────────────────────────────────────────────────────┘

1. USER ACTION
   ├─ Click ScribeButton (or press 'X')
   ├─ Record audio via microphone
   └─ Upload supporting documents (optional)

2. UPLOAD PHASE
   ├─ Create Scribe instance (POST /scribe/)
   ├─ Get signed S3 URLs (POST /scribe_file/)
   ├─ Upload files to S3
   └─ Mark files as uploaded

3. PROCESSING PHASE
   ├─ Backend sends to AI model
   ├─ Poll for completion (GET /scribe/{id}/)
   ├─ Receive structured response
   └─ Validate with Zod schemas

4. REVIEW PHASE
   ├─ Display AI suggestions
   ├─ User reviews field-by-field
   ├─ Accept/reject/edit values
   └─ Submit to parent form

5. COMPLETION
   ├─ Update encounter data
   ├─ Record quota usage
   └─ Save to history
```

---

## Micro-Frontend Architecture

This application is built as a **Module Federation** plugin:

```typescript
// vite.config.ts
federation({
  name: "care_scribe_fe",
  filename: "remoteEntry.js",
  exposes: {
    "./manifest": "./src/manifest.tsx",
  },
  shared: ["react", "react-dom", "react-i18next"],
})
```

### Exposed Manifest

```typescript
// manifest.tsx
const manifest: PluginManifest = {
  plugin: "care_scribe",
  routes: {
    "/scribe/history": HistoryList,
    "/scribe/history/:id": HistoryDetails,
    "/scribe/quotas": Quotas,
    "/scribe/benchmark": Benchmark,
    "/scribe/quota-usage": Usage,
  },
  components: {
    Scribe: Controller,   // Main scribe component
  },
  navItems: [...],        // Navigation items
};
```

---

## Integration with CARE FE App

### Prerequisites

1. **CARE FE** must support micro-frontend plugin architecture
2. Backend API endpoints must be available at `/api/care_scribe/`
3. Authentication token must be stored in `localStorage.care_access_token`

### Step-by-Step Integration

#### Step 1: Build the Plugin

```bash
cd care_scribe_fe
npm install
npm run build
```

This generates:
- `dist/remoteEntry.js` - Module federation entry point
- `dist/assets/` - Static assets

#### Step 2: Host the Plugin

Deploy the `dist/` folder to a static file server or CDN. Example URLs:
- Production: `https://cdn.example.com/care_scribe/remoteEntry.js`
- Development: `http://localhost:5173/remoteEntry.js`

#### Step 3: Configure CARE FE to Load Plugin

In the CARE FE application, add the remote plugin configuration:

```typescript
// In CARE FE's vite.config.ts or webpack config
federation({
  remotes: {
    care_scribe_fe: "care_scribe_fe@https://cdn.example.com/care_scribe/remoteEntry.js",
  },
  shared: ["react", "react-dom", "react-i18next"],
})
```

#### Step 4: Load and Register the Plugin

```typescript
// In CARE FE's plugin loader
import { lazy } from "react";

const CareScribeManifest = lazy(() => import("care_scribe_fe/manifest"));

// Register routes from manifest
const manifest = await CareScribeManifest;
Object.entries(manifest.routes).forEach(([path, Component]) => {
  registerRoute(path, Component);
});

// Register components
const ScribeController = manifest.components.Scribe;
```

#### Step 5: Embed Scribe Component in Encounter Form

```tsx
// In CARE FE's EncounterForm component
import { Scribe } from "care_scribe_fe/manifest";

function EncounterForm({ encounterId, facilityId }) {
  return (
    <div>
      {/* Existing encounter form fields */}
      <PatientDetails />
      <DiagnosisSection />
      <MedicationSection />

      {/* Add Scribe component */}
      <Scribe
        encounter={encounterData}
        facilityId={facilityId}
        onComplete={(data) => {
          // Handle AI-generated data
          updateEncounterFields(data);
        }}
      />
    </div>
  );
}
```

#### Step 6: Add Navigation Items

```typescript
// In CARE FE's navigation config
const navItems = manifest.navItems;

// Add to sidebar/header navigation
navItems.forEach(item => {
  addNavItem({
    path: item.path,
    label: item.label,
    icon: item.icon,
  });
});
```

#### Step 7: Configure Backend API

Ensure CARE backend has the scribe API endpoints:

```python
# Django URL configuration
urlpatterns = [
    path("api/care_scribe/", include("care_scribe.urls")),
]
```

Required models:
- `Scribe` - Stores scribe sessions
- `ScribeFile` - Stores uploaded files
- `Quota` - Manages user/facility quotas

#### Step 8: Set Up Authentication

The plugin expects the auth token in localStorage:

```typescript
// When user logs in to CARE FE
localStorage.setItem("care_access_token", authToken);
```

#### Step 9: Configure i18n

Add the scribe translations namespace:

```typescript
// In CARE FE's i18n config
i18n.addResourceBundle("en", "care_scribe_fe", scribeTranslations);
```

#### Step 10: Test the Integration

1. Navigate to an encounter form
2. Click the floating Scribe button (or press 'X')
3. Record audio or upload documents
4. Review AI-generated suggestions
5. Verify data populates in form fields

---

## Environment Variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `VITE_API_URL` | Backend API base URL | `/api` |
| `VITE_FEDERATION_URL` | Remote entry URL | - |

---

## Development

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Lint code
npm run lint

# Format code
npm run format
```

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `src/manifest.tsx` | Plugin manifest with routes and components |
| `src/components/Controller.tsx` | Main scribe workflow logic |
| `src/utils/api.ts` | All API endpoint definitions |
| `src/utils/structures/*.ts` | FHIR data structure schemas |
| `src/hooks/useSegmentedRecorder.ts` | Audio recording logic |
| `vite.config.ts` | Build and federation configuration |

---

## Troubleshooting

### Common Issues

1. **"Token not found" error**
   - Ensure `localStorage.care_access_token` is set

2. **Plugin not loading**
   - Verify `remoteEntry.js` is accessible
   - Check CORS headers on CDN

3. **API 404 errors**
   - Confirm backend scribe endpoints are deployed
   - Check API URL configuration

4. **Recording not working**
   - Verify microphone permissions
   - Check browser MediaRecorder support

5. **Quota exceeded**
   - Admin must allocate more tokens
   - Check facility quota settings




                                                                                                                            
  What is Care Scribe FE?                                                                                                     
                                                                                                                              
  An AI-powered clinical documentation micro-frontend that integrates with the CARE healthcare system. It allows clinicians   
  to:                                                                                                                         
  - Record audio during patient encounters                                                                                    
  - Upload supporting documents (images)                                                                                      
  - Get AI-generated structured clinical data (diagnoses, medications, allergies, etc.)                                       
  - Review and approve suggestions before saving                                                                              
                                                                                                                              
  Key Architecture                                                                                                            
                                                                                                                              
  - React 19 + TypeScript with Vite                                                                                           
  - Module Federation for micro-frontend plugin architecture                                                                  
  - Zod schemas for FHIR-compliant data structures                                                                            
  - React Query for server state management                                                                                   
                                                                                                                              
  Integration Steps for CARE FE App                                                                                           
                                                                                                                              
  1. Build & Deploy Plugin                                                                                                    
                                                                                                                              
  npm install && npm run build                                                                                                
  # Deploy dist/ folder to CDN                                                                                                
                                                                                                                              
  2. Configure CARE FE to Load Remote                                                                                         
                                                                                                                              
  // vite.config.ts in CARE FE                                                                                                
  federation({                                                                                                                
    remotes: {                                                                                                                
      care_scribe_fe: "care_scribe_fe@https://your-cdn.com/remoteEntry.js",                                                   
    },                                                                                                                        
    shared: ["react", "react-dom", "react-i18next"],                                                                          
  })                                                                                                                          
                                                                                                                              
  3. Import and Use Components                                                                                                
                                                                                                                              
  // In CARE FE encounter form                                                                                                
  const { Scribe } = await import("care_scribe_fe/manifest");                                                                 
                                                                                                                              
  <Scribe                                                                                                                     
    encounter={encounterData}                                                                                                 
    facilityId={facilityId}                                                                                                   
    onComplete={(data) => updateForm(data)}                                                                                   
  />                                                                                                                          
                                                                                                                              
  4. Backend Requirements                                                                                                     
                                                                                                                              
  - Deploy /api/care_scribe/ endpoints (scribe, quota, file upload)                                                           
  - Ensure auth token is in localStorage.care_access_token                                                                    
                                                                                                                              
  5. Register Routes                                                                                                          
                                                                                                                              
  The plugin exposes routes:                                                                                                  
  - /scribe/history - Session history                                                                                         
  - /scribe/quotas - Admin quota management                                                                                   
  - /scribe/benchmark - AI model benchmarking                                                                                 
  - /scribe/quota-usage - Usage statistics                                                                                    
                                                                                                                              
  The full documentation with detailed integration steps, API endpoints, data structures, and troubleshooting is now in       
  understanding.md.                                                                                                           
                                                                                                                              
