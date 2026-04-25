# Syncie — Phase 5: Sync & Transfer (4 Steps) + Phase 6: Polish (4 Steps)

---

## Phase 5: Sync & Transfer

> [!IMPORTANT]
> Complete Phases 1–4 first. This phase implements the actual photo download pipeline.

### Step 5.1 — Transfer Queue with Priority

```
In the Syncie project, create the transfer queue that manages photo downloads with a priority system.

FILE: src/services/transferQueue.ts

This is the download orchestrator. It pulls photos from peers in priority order.

Export class TransferQueue:

Properties:
- queue: Array<QueueItem> — sorted by priority
- activeTransfers: Map<string, AbortController> — currently downloading
- maxConcurrent: number = 3 — max parallel downloads
- isPaused: boolean = false

Types:
interface QueueItem {
  photoId: string;
  ownerId: string;      // deviceId of owner
  ownerIp: string;
  ownerPort: number;
  quality: 'thumbnail' | 'full';
  priority: number;     // lower = higher priority
  retryCount: number;
  maxRetries: number;   // default 3
  addedAt: Date;
}

Priority levels (lower number = downloaded first):
- 0: Thumbnails for currently visible grid items
- 1: Thumbnails for all other items  
- 2: Full-res for photos user explicitly tapped "Save"
- 3: Full-res batch download ("Save All" button)

Methods:

1. enqueue(items: QueueItem[]): void
   - Add items to queue, sort by priority
   - Deduplicate by photoId + quality
   - Start processing if not already running

2. dequeue(photoId: string): void — remove from queue

3. async processQueue(): void
   - While queue has items and activeTransfers.size < maxConcurrent:
     - Take next item from queue
     - Start download in background
     - On complete: update photosStore syncStatus, remove from active
     - On fail: increment retryCount, re-enqueue with lower priority if retries remain
     - Continue processing

4. async downloadItem(item: QueueItem): Promise<void>
   - Determine save path: thumbnails → app cache dir, full → app documents dir
   - Call httpClient.downloadPhoto with progress callback
   - Update photosStore.downloadProgress during download
   - On success: update syncStatus to 'synced' (full) or 'thumbnail' (thumbnail)
   - On fail: update syncStatus to 'failed'

5. pause(): void — pause processing (don't cancel active)
6. resume(): void — resume processing
7. cancelAll(): void — abort all active, clear queue
8. cancelPhoto(photoId: string): void — cancel specific photo

9. getProgress(): { total: number, completed: number, failed: number, downloading: number }

Integrate with photosStore — update progress and status in real-time.
```

---

### Step 5.2 — Sync Engine Integration

```
In the Syncie project, extend the sync engine to handle automatic thumbnail fetching and user-initiated full downloads.

FILE: src/services/syncEngine.ts (MODIFY — add to existing file from Phase 4)

Add these methods:

1. async onNewPhotosReceived(photos: SharedPhoto[]): void
   - Called when manifest_updated WebSocket message arrives
   - For each new photo:
     - Add to photosStore with syncStatus: 'pending'
     - Create QueueItem for thumbnail download (priority 1)
     - Enqueue all thumbnails in transferQueue
   - This means thumbnails download automatically in background

2. async saveAllPhotos(): Promise<void>
   - Get all photos where syncStatus !== 'synced'
   - For each, create QueueItem for full-res download (priority 3)
   - Enqueue all in transferQueue

3. async savePhoto(photoId: string): Promise<void>
   - Create QueueItem for full-res download (priority 2 — user explicitly wants this)
   - Enqueue in transferQueue

4. async onPhotoDownloaded(photoId: string, quality: 'thumbnail' | 'full', localPath: string): void
   - Update SharedPhoto in photosStore:
     - If thumbnail: set thumbnailUri = localPath, syncStatus = 'thumbnail'
     - If full: set fullUri = localPath, syncStatus = 'synced'
   - If full: save to device gallery via mediaLibrary.savePhotoToGallery

5. getSourcesForPhoto(photoId: string): Array<{ ip: string, port: number }>
   - Look up the photo owner in session members
   - In future: could also return other members who have already downloaded it (mesh)
   - For v1: just return the owner's IP

FILE: src/hooks/useSyncStatus.ts
Custom hook:
- Returns overall sync progress from photosStore
- Returns transferQueue progress
- Returns { saveAllPhotos, savePhoto } functions
- Provides a "X of Y photos synced" string
- Provides isSyncing: boolean
```

---

### Step 5.3 — SHA-256 Verification + Download Integrity

```
In the Syncie project, add file integrity verification to downloads.

FILE: src/utils/fileUtils.ts

Export:

1. async calculateSha256(filePath: string): Promise<string>
   - Read file and compute SHA-256 hash
   - Use expo-crypto: Crypto.digestStringAsync(CryptoDigestAlgorithm.SHA256, ...)
   - Or use react-native-fs to read in chunks and hash incrementally for large files
   - Return hex string

2. async verifyFileIntegrity(filePath: string, expectedHash: string): Promise<boolean>
   - Calculate SHA-256 of downloaded file
   - Compare with expectedHash
   - Return true if match

3. async getFileSize(filePath: string): Promise<number>
   - Return file size in bytes

4. async fileExists(filePath: string): Promise<boolean>
   - Check if file exists

5. getAppCacheDir(): string — returns app's cache directory path
6. getAppDocumentsDir(): string — returns app's documents directory path  
7. getThumbnailPath(photoId: string): string — returns path where thumbnail should be saved
8. getFullPhotoPath(photoId: string, extension: string): string — returns path for full photo

MODIFY src/services/transferQueue.ts — downloadItem method:
- After download completes, call verifyFileIntegrity
- If hash mismatch: delete the file, mark as failed, retry
- Log hash verification result

MODIFY src/services/httpServer.ts — GET /photo/:id handler:
- Before serving, compute SHA-256 of the file
- Set X-Syncie-Checksum header with the hash
- (Cache the hash in memory after first computation)

This ensures photos aren't corrupted during transfer. Works identically on iOS and Android.
```

---

### Step 5.4 — Resume Interrupted Transfers

```
In the Syncie project, add support for resuming interrupted downloads.

MODIFY src/services/transferQueue.ts:

1. Persist queue state:
   - On every queue change, save current queue to MMKV (react-native-mmkv)
   - Key: "syncie_transfer_queue_{sessionId}"
   - On app restart / reconnection, restore queue from MMKV
   - Resume processing

2. Range request support in downloadItem:
   - Before starting download, check if partial file exists at savePath
   - If partial file exists, get its size
   - Send Range header: "Range: bytes={existingSize}-"
   - Append to existing file instead of overwriting
   - Adjust progress calculation to account for already-downloaded bytes

MODIFY src/services/httpServer.ts — GET /photo/:id handler:
   - Check for Range header in request
   - If present: send 206 Partial Content with correct Content-Range header
   - Read file from the requested byte offset
   - If no Range header: send full file as before (200 OK)

MODIFY src/services/httpClient.ts — downloadPhoto:
   - Accept optional startByte parameter
   - If startByte > 0, add Range header to request
   - Handle 206 response (append mode)

Add connection recovery:
- In SyncieWebSocket client: on disconnect, attempt reconnection every 3 seconds
- On reconnect: fetch latest manifest, resume queue
- In transferQueue: on network state change (NetInfo), pause/resume queue

MODIFY src/hooks/useNetworkInfo.ts:
- Monitor WiFi connection state via NetInfo
- If WiFi drops: pause transfer queue, show "Reconnecting..." status
- If WiFi returns: resume queue, reconnect WebSocket
```

---

## Phase 6: Polish

### Step 6.1 — Photo Viewer

```
In the Syncie project, build the full-screen photo viewer.

FILE: src/screens/PhotoViewerScreen.tsx

PRESENTATION: Full-screen, transparent modal (dark overlay)

FEATURES:
- Receives photoId and sessionId from route params
- Look up SharedPhoto from photosStore
- Display the photo using expo-image:
  - If fullUri exists: show full resolution
  - If only thumbnailUri: show thumbnail with "Tap to download full quality" button
  - contentFit: 'contain'

GESTURES (use react-native-gesture-handler + react-native-reanimated):
- Pinch to zoom (min 1x, max 5x scale)
- Double-tap to toggle between 1x and 2x zoom
- Pan when zoomed in
- Swipe down to dismiss (translateY > 100 → dismiss with fade)
- Horizontal swipe: navigate to prev/next photo in the grid

OVERLAY (semi-transparent gradient at top and bottom):
- TOP: Back button (←), owner name + timestamp
  - "Shared by Rohit • 2h ago"
  - Fades out after 3 seconds, tap to show again
  
- BOTTOM: Action buttons
  - "Save to Gallery" (download icon) — if not yet synced, downloads then saves
  - "Share" (share icon) — uses RN Share API to share to other apps
  - Shows download progress if downloading

TRANSITIONS:
- Enter: shared element transition from grid (or fade-in if not supported)
- Exit: fade out + scale down to origin

STATUS BAR: hidden during full-screen view
Works on both iOS and Android.
```

---

### Step 6.2 — Animations & Transitions

```
In the Syncie project, add polished animations throughout the app using react-native-reanimated.

SCREEN TRANSITIONS:
- Home → CreateLobby: slide from right
- Home → Join: slide from right  
- Join → Session: custom transition — circle expand from the "Join" button position
- Session → PhotoPicker: slide up (modal)
- Grid item → PhotoViewer: shared element transition (or fade + scale)

COMPONENT ANIMATIONS:

1. HomeScreen:
   - Logo/title: fade in + slide up from 30px below (duration: 600ms, easing: easeOut)
   - Buttons: staggered fade in, 200ms delay between each
   - Subtle floating animation on the camera emoji (translateY oscillation, 3s loop)

2. CreateLobbyScreen:
   - QR Code: scale from 0 → 1 with spring (damping: 12)
   - PIN digits: staggered pop-in (scale 0→1), 100ms between each
   - New member joining: slide in from right + fade, with a subtle "pop" haptic
   - Pulsing border on QR code while waiting (opacity oscillation 0.3 → 1)

3. JoinScreen:
   - QR scanner corner brackets: subtle pulse animation
   - Group cards: staggered entrance (fade + slide up)
   - Scanning indicator: three dots cycling (opacity animation)

4. SessionScreen:
   - Tab switch: smooth cross-fade
   - Photo grid items: fade in as they load (opacity 0→1, 200ms)
   - FAB: scale 0→1 on mount with spring
   - Sync progress bar: animated width with spring easing
   - "Save All" bottom bar: slide up from bottom

5. PhotoPicker:
   - Selection checkmark: scale spring (0→1, overshoot)
   - Counter badge: animate number changes (scale pop)
   - "Share" button: slide up when first photo selected

MICRO-INTERACTIONS:
- All buttons: scale 0.96 on press, spring back
- Cards: scale 0.98 on press
- Haptic feedback on: photo selection, PIN digit entry, successful join, errors

Use Reanimated's useAnimatedStyle, withSpring, withTiming, and FadeIn/SlideInRight layout animations where appropriate.
```

---

### Step 6.3 — Error Handling & Connection Recovery

```
In the Syncie project, add comprehensive error handling throughout the app.

FILE: src/utils/errorHandler.ts

Export:
1. handleNetworkError(error: Error, context: string): void
   - Log error with context
   - Show appropriate user-facing toast/alert:
     - Connection refused → "Couldn't reach the host. Are you on the same WiFi?"
     - Timeout → "Connection timed out. The host may have left."
     - PIN error → "Wrong PIN. Check with the host and try again."
   - Track error count per context for potential auto-recovery

2. handleTransferError(error: Error, photoId: string): void
   - Update photo syncStatus to 'failed' in store
   - If retryable: re-enqueue with delay
   - If persistent (3+ fails): show user notification

FILE: src/components/Toast.tsx
- Lightweight toast notification system
- Types: success (accent), error (error), info (primary), warning (warning)
- Auto-dismiss after 3 seconds
- Slides down from top with spring animation
- Queue multiple toasts

FILE: src/components/ConnectionStatus.tsx
Props: { status: 'connected' | 'reconnecting' | 'disconnected' }
- Thin banner at top of screen:
  - Connected: hidden (no banner)
  - Reconnecting: warning colored bar, "Reconnecting..." with spinner
  - Disconnected: error colored bar, "Disconnected" with retry button
- Animate in/out (slide down/up)

CONNECTION RECOVERY FLOW:
- Monitor WiFi via useNetworkInfo hook
- On WiFi drop: show "Reconnecting..." banner, pause transfers
- On WiFi restore: attempt WebSocket reconnect, resume transfers
- On member disconnect: show in Members tab, gray out their photos
- On coordinator disconnect (member view): show alert "Host disconnected. Retry or leave?"
  - "Retry" → attempt reconnection for 30 seconds
  - "Leave" → navigate to Home

EDGE CASES to handle:
- App backgrounded during transfer: pause gracefully, resume on foreground
- Multiple groups on same network: PIN disambiguates
- Same photo shared by two people: deduplicate by SHA-256 hash
- Storage full during download: catch error, notify user, pause queue
- Device IP changes (WiFi reconnect): update own info, re-announce

Add error handling to ALL httpClient calls, all WebSocket operations, and all file operations.
```

---

### Step 6.4 — Performance & Battery Optimization

```
In the Syncie project, optimize for performance and battery life.

PHOTO GRID PERFORMANCE:
- FlashList: set estimatedItemSize accurately (screen.width / numColumns)
- expo-image: use cachePolicy 'memory-disk', set recyclingKey on grid items
- Thumbnail resolution: 200x200 max for grid, reduces memory
- Only load visible items + 1 screen buffer
- Use React.memo on PhotoGridItem with custom comparison (only re-render if photo.syncStatus changes)

NETWORK PERFORMANCE:
- Batch thumbnail downloads: max 3 concurrent (already in transferQueue)
- Full-res downloads: max 2 concurrent (they're larger)
- Compress API responses with gzip if supported
- Cache manifest locally — only fetch delta on reconnect
- Subnet scan: batch 20 concurrent, 1 second timeout per IP

BATTERY OPTIMIZATION:
- Reduce multicast beacon frequency when all members connected (5s → 15s)
- Stop mDNS/multicast scanning once joined (only host keeps advertising)
- Pause background transfers when app is backgrounded (AppState listener)
- Resume on foreground
- Dim transfer activity when battery < 20% (reduce concurrent downloads to 1)

MEMORY:
- Clear thumbnail cache when session ends
- Limit in-memory photo manifest to metadata only (no image data in Zustand)
- Use pagination for gallery access (100 at a time)
- Clean up TCP sockets and listeners properly on unmount (avoid leaks)

FILE: src/hooks/useAppState.ts
Custom hook:
- Monitor AppState (active, background, inactive)
- On background: pause transferQueue, reduce beacon frequency
- On foreground: resume transferQueue, restore beacon frequency
- On inactive (iOS): prepare for potential termination

Add these optimizations across all relevant files. This is a refinement pass, not new features.
```

---

## Final Integration Testing Checklist

> [!IMPORTANT]
> Run these tests on **both Android and iOS** devices/simulators.

```
TESTING PROMPT FOR GEMINI PRO:

Review the entire Syncie codebase and ensure:

1. ALL imports resolve correctly (no missing modules)
2. ALL TypeScript types are consistent across files
3. ALL navigation routes match RootStackParamList
4. ALL Zustand store actions update state immutably
5. ALL native module calls have try-catch error handling
6. ALL screen components use the theme (no hardcoded colors/sizes)
7. ALL cleanup functions are called on unmount (useEffect returns)
8. ALL file paths use platform-appropriate separators

Then create test scenarios:
- Unit tests for: generatePin, generateId, parseSyncieUrl, buildSyncieUrl, subnetScanner, calculateSha256
- Integration test: create session → verify PIN/QR generated → mock join → verify member added
- Component snapshot tests for: PINDisplay, PINInput, GroupCard, MemberCard, PhotoGridItem

Run: npx expo prebuild --clean
Run: npx expo run:android  
Run: npx expo run:ios
Verify: Home screen renders, navigation works, theme applied consistently.
```
