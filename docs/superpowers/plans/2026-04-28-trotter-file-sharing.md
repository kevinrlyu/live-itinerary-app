# .trotter File Sharing Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let users export a trip as a `.trotter` file and share it, and let recipients import that file to get the full itinerary — no AI, no network, purely deterministic.

**Architecture:** A `.trotter` file is JSON containing the trip data (days, activities, culinary specialties) with personal data stripped (expenses, doc URL). Export writes a temp file and opens the iOS share sheet. Import supports two paths: (1) a manual file picker in the app, and (2) a registered file type handler so tapping a `.trotter` file in iOS opens it directly in Trotter (production builds only).

**Tech Stack:** `expo-file-system`, `expo-sharing`, `expo-document-picker`, `expo-linking` (already available via Expo)

---

## File Structure

| File | Action | Responsibility |
|------|--------|----------------|
| `src/utils/trotterFile.ts` | Create | Export (Trip → JSON file) and import (JSON file → Trip) logic |
| `src/components/TripDrawer.tsx` | Modify | Add "Share" button per trip row |
| `src/screens/ImportScreen.tsx` | Modify | Add "Import from file" button |
| `App.tsx` | Modify | Handle incoming `.trotter` file URLs (deep link), wire up share/import-from-file callbacks |
| `app.json` | Modify | Register `.trotter` file type handler (`CFBundleDocumentTypes`) |
| `package.json` | Modify | Add new dependencies |

---

### Task 1: Install dependencies

**Files:**
- Modify: `package.json`

- [ ] **Step 1: Install expo packages**

```bash
npx expo install expo-file-system expo-sharing expo-document-picker
```

- [ ] **Step 2: Verify installation**

```bash
npx expo install --check
```

- [ ] **Step 3: Commit**

```bash
git add package.json package-lock.json
git commit -m "chore: add expo-file-system, expo-sharing, expo-document-picker"
```

---

### Task 2: Create trotterFile.ts — export and import logic

**Files:**
- Create: `src/utils/trotterFile.ts`

- [ ] **Step 1: Create the export/import utility**

```typescript
import * as FileSystem from 'expo-file-system';
import * as Sharing from 'expo-sharing';
import * as DocumentPicker from 'expo-document-picker';
import { Trip, Day, Activity, CulinaryRegion } from '../types';

const TROTTER_VERSION = 1;

interface TrotterFile {
  version: number;
  title: string;
  days: Day[];
  defaultCurrency: string;
  culinarySpecialties?: CulinaryRegion[];
}

/**
 * Strip personal data and serialize a Trip to a shareable format.
 * Removes: expenses, trip ID, doc URL.
 * Resets: completed states to false.
 */
function tripToTrotterData(trip: Trip): TrotterFile {
  return {
    version: TROTTER_VERSION,
    title: trip.title,
    defaultCurrency: trip.defaultCurrency,
    days: trip.days.map((day) => ({
      ...day,
      activities: day.activities.map((a) => {
        const { expense, ...rest } = a;
        return { ...rest, completed: false };
      }),
    })),
    culinarySpecialties: trip.culinarySpecialties?.map((region) => ({
      ...region,
      items: region.items.map((item) => ({ ...item, checked: false })),
    })),
  };
}

/**
 * Export a trip as a .trotter file and open the iOS share sheet.
 */
export async function exportTrotterFile(trip: Trip): Promise<void> {
  const data = tripToTrotterData(trip);
  const json = JSON.stringify(data, null, 2);
  const safeName = trip.title.replace(/[^a-zA-Z0-9_\- ]/g, '').trim() || 'trip';
  const filePath = `${FileSystem.cacheDirectory}${safeName}.trotter`;

  await FileSystem.writeAsStringAsync(filePath, json, {
    encoding: FileSystem.EncodingType.UTF8,
  });

  await Sharing.shareAsync(filePath, {
    mimeType: 'application/json',
    UTI: 'public.json',
  });
}

/**
 * Open the document picker for .trotter files and parse the selected file.
 * Returns null if the user cancels.
 */
export async function pickAndImportTrotterFile(): Promise<Trip | null> {
  const result = await DocumentPicker.getDocumentAsync({
    type: '*/*',
    copyToCacheDirectory: true,
  });

  if (result.canceled || !result.assets || result.assets.length === 0) {
    return null;
  }

  const asset = result.assets[0];
  return importTrotterFileFromUri(asset.uri);
}

/**
 * Import a .trotter file from a file URI (used by both picker and deep link).
 */
export async function importTrotterFileFromUri(uri: string): Promise<Trip> {
  const json = await FileSystem.readAsStringAsync(uri, {
    encoding: FileSystem.EncodingType.UTF8,
  });

  const data: TrotterFile = JSON.parse(json);

  if (!data.title || !data.days || !Array.isArray(data.days)) {
    throw new Error('Invalid .trotter file: missing title or days');
  }

  const id = `trip_${Date.now()}_${Math.random().toString(36).slice(2, 7)}`;

  return {
    id,
    docUrl: '',
    title: data.title,
    days: data.days,
    defaultCurrency: data.defaultCurrency || 'USD',
    culinarySpecialties: data.culinarySpecialties,
  };
}
```

- [ ] **Step 2: Verify the file compiles**

```bash
npx tsc --noEmit src/utils/trotterFile.ts
```

- [ ] **Step 3: Commit**

```bash
git add src/utils/trotterFile.ts
git commit -m "feat: add .trotter file export/import utility"
```

---

### Task 3: Add "Share" button to TripDrawer

**Files:**
- Modify: `src/components/TripDrawer.tsx`

The TripDrawer already shows a refresh (↻) and delete (✕) button per trip row. Add a share button (iOS share icon ↗) to the left of the existing action buttons.

- [ ] **Step 1: Add onShareTrip prop to TripDrawer**

Add `onShareTrip: (id: string) => void` to the `Props` interface (line 22 area). Thread it through to `DraggableTripList` and `TripRow`.

- [ ] **Step 2: Add the share button to TripRow**

In the `tripActions` View (around line 273), add a share button before the refresh button:

```tsx
<TouchableOpacity
  onPress={() => onSharePress(item)}
  style={styles.refreshButton}
  disabled={disableActions || isDragging}
>
  <Text style={[styles.refreshText, { color: colors.accent }, disableActions && styles.refreshTextDisabled]}>↗</Text>
</TouchableOpacity>
```

- [ ] **Step 3: Wire up the share callback in TripDrawer**

In the `TripDrawer` component, pass `onShareTrip` through:

```tsx
<DraggableTripList
  ...
  onSharePress={(trip) => onShareTrip(trip.id)}
/>
```

- [ ] **Step 4: Commit**

```bash
git add src/components/TripDrawer.tsx
git commit -m "feat: add share button to trip drawer rows"
```

---

### Task 4: Add "Import from File" button to ImportScreen

**Files:**
- Modify: `src/screens/ImportScreen.tsx`

- [ ] **Step 1: Add onImportFromFile prop**

Add `onImportFromFile?: () => void` to the `Props` interface.

- [ ] **Step 2: Add the button below the existing Import button**

After the "Import Itinerary" TouchableOpacity (around line 128), add:

```tsx
{onImportFromFile && (
  <TouchableOpacity
    style={[styles.fileButton, { borderColor: colors.accent }]}
    onPress={onImportFromFile}
    disabled={loading}
  >
    <Text style={[styles.fileButtonText, { color: colors.accent }]}>Import from File</Text>
  </TouchableOpacity>
)}
```

- [ ] **Step 3: Add styles**

```typescript
fileButton: {
  borderRadius: 12,
  padding: 16,
  alignItems: 'center',
  marginBottom: 12,
  borderWidth: 1,
},
fileButtonText: {
  fontSize: 14,
  fontWeight: '600',
},
```

- [ ] **Step 4: Commit**

```bash
git add src/screens/ImportScreen.tsx
git commit -m "feat: add 'Import from File' button to import screen"
```

---

### Task 5: Wire everything together in App.tsx

**Files:**
- Modify: `App.tsx`

- [ ] **Step 1: Add imports**

```typescript
import { exportTrotterFile, pickAndImportTrotterFile, importTrotterFileFromUri } from './src/utils/trotterFile';
import * as Linking from 'expo-linking';
```

- [ ] **Step 2: Add handleShareTrip callback**

After the existing handler callbacks (around the `handleReorderTrips` area):

```typescript
const handleShareTrip = useCallback(async (tripId: string) => {
  const tripToShare = tripId === trip?.id ? trip : await loadTripFull(tripId);
  if (!tripToShare) return;
  try {
    await exportTrotterFile(tripToShare);
  } catch (err: any) {
    Alert.alert('Share Failed', err.message || 'Something went wrong.');
  }
}, [trip]);
```

- [ ] **Step 3: Add handleImportFromFile callback**

```typescript
const handleImportFromFile = useCallback(async () => {
  try {
    const imported = await pickAndImportTrotterFile();
    if (!imported) return; // user cancelled
    await saveTripFull(imported);
    const meta: TripMeta = {
      id: imported.id,
      title: imported.title,
      dateRange: buildDateRange(imported),
      docUrl: '',
    };
    const list = await loadTripList();
    await saveTripList([...list, meta]);
    setTripList([...list, meta]);
    await saveActiveTripId(imported.id);
    setTrip(imported);
    setShowImport(false);
    setDrawerOpen(false);
  } catch (err: any) {
    Alert.alert('Import Failed', err.message || 'Invalid .trotter file.');
  }
}, []);
```

- [ ] **Step 4: Add deep link handler for .trotter files**

Inside the `useEffect` that runs on mount (the one with `migrateOldStorage`), after loading is complete, add a Linking listener:

```typescript
const handleUrl = async (event: { url: string }) => {
  if (!event.url) return;
  // Handle file:// URLs for .trotter files
  const url = event.url;
  if (url.endsWith('.trotter') || url.includes('.trotter')) {
    try {
      const imported = await importTrotterFileFromUri(url);
      await saveTripFull(imported);
      const meta: TripMeta = {
        id: imported.id,
        title: imported.title,
        dateRange: buildDateRange(imported),
        docUrl: '',
      };
      const list = await loadTripList();
      await saveTripList([...list, meta]);
      setTripList([...list, meta]);
      await saveActiveTripId(imported.id);
      setTrip(imported);
    } catch (err: any) {
      Alert.alert('Import Failed', err.message || 'Invalid .trotter file.');
    }
  }
};

// Check if app was opened with a .trotter file
Linking.getInitialURL().then((url) => {
  if (url) handleUrl({ url });
});

// Listen for incoming URLs while app is running
const subscription = Linking.addEventListener('url', handleUrl);
return () => subscription.remove();
```

- [ ] **Step 5: Pass callbacks to components**

Pass `onShareTrip={handleShareTrip}` to `TripDrawer`.

Pass `onImportFromFile={handleImportFromFile}` to both `ImportScreen` instances (the inline one and the Modal one).

- [ ] **Step 6: Commit**

```bash
git add App.tsx
git commit -m "feat: wire up .trotter export, import-from-file, and deep link handling"
```

---

### Task 6: Register .trotter file type in app.json

**Files:**
- Modify: `app.json`

This enables the "Open in Trotter" option when a user taps a `.trotter` file on iOS. Only works in standalone/TestFlight builds, not Expo Go.

- [ ] **Step 1: Add CFBundleDocumentTypes to infoPlist**

In `app.json` under `expo.ios.infoPlist`, add:

```json
"CFBundleDocumentTypes": [
  {
    "CFBundleTypeName": "Trotter Itinerary",
    "CFBundleTypeRole": "Viewer",
    "LSHandlerRank": "Owner",
    "LSItemContentTypes": ["public.json"],
    "CFBundleTypeExtensions": ["trotter"]
  }
]
```

The full `infoPlist` section becomes:

```json
"infoPlist": {
  "ITSAppUsesNonExemptEncryption": false,
  "LSApplicationQueriesSchemes": [
    "iosamap"
  ],
  "CFBundleDocumentTypes": [
    {
      "CFBundleTypeName": "Trotter Itinerary",
      "CFBundleTypeRole": "Viewer",
      "LSHandlerRank": "Owner",
      "LSItemContentTypes": ["public.json"],
      "CFBundleTypeExtensions": ["trotter"]
    }
  ]
}
```

- [ ] **Step 2: Commit**

```bash
git add app.json
git commit -m "feat: register .trotter file type for iOS open-in support"
```

---

### Task 7: Test end-to-end

- [ ] **Step 1: Test export in Expo Go**

Open an existing trip, open the drawer, tap the share (↗) button. The iOS share sheet should appear with a `TripName.trotter` file. Share it via AirDrop or save to Files.

- [ ] **Step 2: Test import via file picker in Expo Go**

Open the import screen, tap "Import from File", pick the `.trotter` file from Files. The trip should appear in the trip list with all days, activities, and culinary data — but no expenses and all items uncompleted.

- [ ] **Step 3: Test deep link in TestFlight build**

After building with EAS, receive a `.trotter` file via AirDrop/Messages. Tap the file — iOS should offer "Open in Trotter". The trip should import automatically.

- [ ] **Step 4: Final commit**

```bash
git add -A
git commit -m "feat: .trotter file sharing — export via share sheet, import via picker and deep link"
```
