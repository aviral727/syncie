# Syncie — Phase 3: Networking Core (5 Steps) + Phase 4: Photo Engine (5 Steps)

---

## Phase 3: Networking Core

> [!IMPORTANT]
> Complete Phases 1–2 first. This phase adds the actual HTTP server, REST API, and real networking.

### Step 3.1 — Local HTTP Server

```
In the Syncie project, create the local HTTP server that runs on each device, serving the REST API.

FILE: src/services/httpServer.ts

Use react-native-tcp-socket to create a basic HTTP server (or react-native-http-bridge if it's simpler — check which is available in the installed deps).

The server listens on DEFAULT_PORT (8734) and handles these routes:

ROUTER — parse incoming HTTP requests (method + path) and route to handlers:

1. GET /api/syncie/v1/info
   - Returns device and group info JSON (see Implementation Plan GET /info response)
   - Pull current session from sessionStore
   - If no active session, return { app: "syncie", version: "1.0", deviceId, deviceName, group: null }

2. POST /api/syncie/v1/join
   - Parse JSON body: { deviceId, deviceName, platform, port, pin }
   - Validate PIN against current session's pin
   - If wrong PIN: return 403 { error: "invalid_pin", message: "The PIN you entered is incorrect" }
   - If correct: add member to session, return 200 with session info + manifest
   - Notify all connected WebSocket clients of new member

3. POST /api/syncie/v1/leave
   - Parse body: { deviceId }
   - Remove member from session
   - Return 200 OK
   - Notify WebSocket clients

4. GET /api/syncie/v1/manifest
   - Return current photo manifest (all shared photos metadata)
   - Pull from photosStore

5. POST /api/syncie/v1/manifest/update
   - Parse body: array of SharedPhoto metadata objects
   - Add to manifest in photosStore
   - Notify WebSocket clients
   - Return 200 OK

6. GET /api/syncie/v1/photo/:id?quality=full|thumbnail
   - Read photo from device storage
   - Stream binary response with headers: Content-Type, Content-Length, X-Syncie-Checksum
   - If quality=thumbnail, serve the cached thumbnail
   - If quality=full, stream the original file using chunked transfer
   - Use react-native-fs to read the file

7. POST /api/syncie/v1/cancel
   - Cancel ongoing transfer session
   - Return 200 OK

Export:
- startServer(): Promise<{ port: number, ip: string }>
- stopServer(): void
- isRunning(): boolean

The HTTP parsing needs to be manual since we're using raw TCP sockets:
- Parse HTTP request line (method, path, HTTP version)
- Parse headers (Content-Type, Content-Length)
- Parse body for POST requests
- Send proper HTTP responses with status codes, headers, and body

Keep it simple — no need for a full HTTP framework. A basic request parser + response builder is sufficient.
Both iOS and Android use the same TCP socket API.
```

---

### Step 3.2 — HTTP Client Service

```
In the Syncie project, create the HTTP client for making requests to peer devices.

FILE: src/services/httpClient.ts

This wraps fetch/axios to communicate with other devices' REST APIs.

Export these functions (all async):

1. getDeviceInfo(ip: string, port: number): Promise<DeviceInfo>
   - GET http://{ip}:{port}/api/syncie/v1/info
   - Timeout: 3 seconds
   - Returns parsed JSON

2. joinGroup(ip: string, port: number, params: { deviceId, deviceName, platform, port: number, pin: string }): Promise<JoinResponse>
   - POST http://{ip}:{port}/api/syncie/v1/join
   - Body: JSON params
   - Returns session info or throws error with status code
   - Handle 403 specifically → throw PinError("Wrong PIN")

3. leaveGroup(ip: string, port: number, deviceId: string): Promise<void>
   - POST /leave with { deviceId }

4. getManifest(ip: string, port: number): Promise<SharedPhoto[]>
   - GET /manifest
   - Returns array of SharedPhoto metadata

5. updateManifest(ip: string, port: number, photos: SharedPhoto[]): Promise<void>
   - POST /manifest/update with photo metadata array

6. downloadPhoto(ip: string, port: number, photoId: string, quality: 'full' | 'thumbnail', savePath: string, onProgress?: (progress: number) => void): Promise<string>
   - GET /photo/{photoId}?quality={quality}
   - Stream response to savePath using react-native-fs downloadFile
   - Call onProgress with 0-1 progress value
   - Return the saved file path
   - Verify checksum from X-Syncie-Checksum header

7. cancelTransfer(ip: string, port: number): Promise<void>
   - POST /cancel

Create custom error classes:
- SyncieNetworkError (connection failed)
- SynciePinError (wrong PIN - 403)
- SyncieTimeoutError (request timed out)

All functions should use AbortController for timeouts. Use constants for default port and API base path.
```

---

### Step 3.3 — WebSocket for Real-time Updates

```
In the Syncie project, create a WebSocket-like real-time communication layer using TCP sockets.

FILE: src/services/websocket.ts

Since we can't use browser WebSockets, implement a simple message-passing protocol over TCP using react-native-tcp-socket.

PROTOCOL: Simple newline-delimited JSON messages over a persistent TCP connection.
Each message is a JSON object followed by \n.

Message types:
- { type: "member_joined", data: Member }
- { type: "member_left", data: { deviceId: string } }
- { type: "manifest_updated", data: { photos: SharedPhoto[], fromDeviceId: string } }
- { type: "member_status", data: { deviceId: string, isOnline: boolean } }
- { type: "session_ended", data: {} }
- { type: "ping", data: {} }
- { type: "pong", data: {} }

Export a class SyncieWebSocket:

Constructor(role: 'server' | 'client')

Server mode (coordinator):
- listen(port: number): void — listens on port+1 (8735) for client connections
- broadcast(message: object): void — sends to ALL connected clients
- send(clientId: string, message: object): void — sends to specific client
- onMessage callback
- clients: Map of connected client sockets

Client mode (member):
- connect(ip: string, port: number): void — connects to coordinator's WS port
- send(message: object): void
- onMessage callback
- Reconnection logic: if disconnected, retry every 3 seconds, max 5 retries

Both:
- Heartbeat: send ping every 10 seconds, expect pong within 5 seconds
- If no pong: mark as disconnected
- close(): void — clean shutdown
- onConnect, onDisconnect callbacks

Keep this simple — it's just for real-time notifications. The actual data transfer uses HTTP.
```

---

### Step 3.4 — Session Management Integration

```
In the Syncie project, wire up session creation and joining with real networking.

FILE: src/services/sessionManager.ts

This orchestrates creating and joining sessions, tying together httpServer, httpClient, discoveryManager, and websocket.

Export:

1. async createSession(name: string): Promise<Session>
   - Generate session ID (generateSessionId) and PIN (generatePin)
   - Create Session object in sessionStore (role: coordinator)
   - Start HTTP server (httpServer.startServer)
   - Start WebSocket server (new SyncieWebSocket('server'))
   - Start hosting discovery (discoveryManager.startHosting)
   - Return session object

2. async joinSession(group: DiscoveredGroup, pin: string): Promise<Session>
   - Call httpClient.joinGroup with the group's IP, port, and PIN
   - On success: store session in sessionStore (role: member)
   - Start own HTTP server (so other peers can pull photos from us)
   - Connect WebSocket client to coordinator
   - Set up WebSocket message handlers (update store on member_joined, manifest_updated, etc.)
   - Return session

3. async joinViaQR(syncieUrl: string): Promise<Session>
   - Parse the syncie:// URL
   - Call joinSession with extracted ip, port, pin

4. async leaveSession(): Promise<void>
   - If coordinator: broadcast session_ended, stop everything
   - If member: POST /leave to coordinator, disconnect WebSocket
   - Stop own HTTP server
   - Stop discovery
   - Clear sessionStore

5. async endSession(): Promise<void>
   - Coordinator only: broadcast session_ended
   - Stop all services
   - Clear store

FILE: src/hooks/useSession.ts
Custom hook:
- Returns current session, members, role, connectionStatus from sessionStore
- Returns { createSession, joinSession, joinViaQR, leaveSession } from sessionManager
- Handles cleanup on unmount
```

---

### Step 3.5 — Create Lobby Screen (Host View)

```
In the Syncie project, build the full Create Lobby Screen where the host waits for members.

FILE: src/screens/CreateLobbyScreen.tsx

This screen is shown after the host creates a session. It displays the QR code and PIN prominently.

LAYOUT (ScrollView):
1. TOP SECTION — QR Code
   - QRCodeDisplay component, centered
   - The QR encodes: syncie://localIp:port/sessionId?pin=pin
   - Build the URL using networkUtils.buildSyncieUrl

2. DIVIDER — "or share this PIN" text with horizontal lines on each side

3. PIN SECTION
   - PINDisplay component showing the session's 4-digit PIN
   - Large, prominent, easy to read across a room

4. SESSION INFO
   - Session name in h3 (e.g., "Goa Trip 2026")
   - Session code in bodySmall, textSecondary (e.g., "TRIP-4829")

5. MEMBERS SECTION — "Connected Members" header
   - FlatList of connected members
   - Each member: colored dot (🟢) + member name + "(you)" for self
   - Animate new members sliding in from right using LayoutAnimation
   - Show member count badge

6. BOTTOM — "Start Sharing →" button
   - Primary button, full width
   - Disabled until at least 1 other member joins (show "Waiting for members..." when disabled)
   - Enabled: navigates to Session screen

ON MOUNT:
- Call sessionManager.createSession(route.params.sessionName)
- This starts the HTTP server, WebSocket, and discovery advertising

ON UNMOUNT / BACK:
- Show confirmation dialog "End session? All members will be disconnected."
- If confirmed: call sessionManager.endSession()

HEADER:
- Back button (with confirmation)
- Title: "Session Lobby"

Use the theme for ALL styling. Add a subtle pulsing animation on the QR code border while waiting for members.
```

---

## Phase 4: Photo Engine

> [!IMPORTANT]
> Complete Phase 3 first. This phase adds photo access, picking, grid display, and manifest exchange.

### Step 4.1 — Media Library Wrapper

```
In the Syncie project, create a wrapper around expo-media-library for clean photo access.

FILE: src/services/mediaLibrary.ts

Export:

1. async requestPermissions(): Promise<boolean>
   - Request media library permissions (both read and write)
   - On iOS: request both MediaLibrary.requestPermissionsAsync() 
   - Return true if granted, false if denied
   - Handle partial permissions on iOS 14+ (limited access)

2. async getPhotos(params: { first: number, after?: string, album?: string, sortBy?: string }): Promise<{ photos: LocalPhoto[], endCursor: string, hasNextPage: boolean }>
   - Calls MediaLibrary.getAssetsAsync with mediaType: 'photo'
   - Maps results to LocalPhoto type (see below)
   - Supports pagination via cursor
   - Default sort: newest first

3. async getAlbums(): Promise<Array<{ id: string, title: string, count: number }>>
   - Returns all device albums

4. async getPhotoUri(assetId: string): Promise<string>
   - Gets the local file URI for a photo asset
   - On iOS: may need MediaLibrary.getAssetInfoAsync for localUri
   - On Android: asset.uri usually works directly

5. async savePhotoToGallery(fileUri: string, albumName?: string): Promise<string>
   - Saves a downloaded photo to the device gallery
   - Creates "Syncie" album if albumName not specified
   - Returns the new asset ID

6. async generateThumbnail(assetId: string, size: number = 200): Promise<string>
   - Generate a thumbnail for a photo
   - Use expo-image-manipulator or expo-media-library's built-in thumbnail support
   - Save thumbnail to app's cache directory
   - Return the cached thumbnail URI

Type LocalPhoto:
{
  id: string;         // asset ID
  uri: string;        // local URI
  filename: string;
  width: number;
  height: number;
  fileSize: number;
  mimeType: string;
  createdAt: Date;
  duration?: number;  // for videos later
}
```

---

### Step 4.2 — Photos Store

```
In the Syncie project, create the Zustand store for managing shared photos.

FILE: src/store/photosStore.ts

State:
- sharedPhotos: SharedPhoto[] — all photos shared in the session (from all members)
- mySharedIds: string[] — IDs of photos the current user has shared
- downloadQueue: string[] — photo IDs queued for download
- downloadProgress: Map<string, number> — photoId → progress (0-1)
- overallProgress: { total: number, completed: number, failed: number }

Actions:
- addSharedPhotos(photos: SharedPhoto[]): void — merge into sharedPhotos (dedup by id)
- removeSharedPhoto(photoId: string): void
- setMyShared(photoIds: string[]): void — mark which photos I'm sharing
- updateSyncStatus(photoId: string, status: SharedPhoto['syncStatus']): void
- updateDownloadProgress(photoId: string, progress: number): void
- addToDownloadQueue(photoIds: string[]): void
- removeFromDownloadQueue(photoId: string): void
- getPhotosByOwner(ownerId: string): SharedPhoto[] — computed
- getUnsyncedPhotos(): SharedPhoto[] — photos not yet downloaded (status !== 'synced')
- getPendingThumbnails(): SharedPhoto[] — photos where status === 'pending'
- clearAll(): void — reset on session end

Selectors (for performance):
- useAllPhotos() — all shared photos sorted by timestamp
- useMyShares() — only my shared photos
- usePhotosByMember(memberId) — photos from specific member
- useSyncProgress() — overall sync progress
```

---

### Step 4.3 — Photo Picker Screen

```
In the Syncie project, build the photo picker as a full-screen modal.

FILE: src/screens/PhotoPickerScreen.tsx

DESIGN — Full-screen overlay that slides up (modal presentation):

HEADER:
- "Select Photos" title
- Close (X) button on left
- Counter badge on right: "12 selected" (animates count changes)

ALBUM FILTER:
- Horizontal scrollable chips: "All Photos", "Camera", "Screenshots", etc.
- Active chip: primary background, white text
- Inactive: surfaceVariant background, textSecondary

PHOTO GRID:
- 4 columns, 2px gap between items
- Each cell is square (screen width / 4)
- Use FlashList for performance (estimatedItemSize = cellSize)
- Paginated loading: load 100 photos at a time, load more on scroll to bottom
- Show loading spinner at bottom while loading more

PHOTO CELL:
- expo-image component with the photo URI
- On tap: toggle selection
- Selected state: blue overlay (primary + 40% opacity) + white checkmark circle in top-right corner
- Checkmark animates in (scale 0 → 1, spring animation)
- Long press: could show preview (optional, skip for v1)

BOTTOM BAR (sticky):
- "Share X Photos" button (primary, full width)
- Only visible when selection count > 0
- Slides up with animation when first photo selected

ON "Share" press:
- Convert selected LocalPhoto[] to SharedPhoto[] with:
  - id: generate unique photo ID
  - ownerId: current deviceId
  - ownerName: current deviceName
  - syncStatus: 'synced' (it's our own photo)
  - Other fields from LocalPhoto
- Add to photosStore (mySharedIds + sharedPhotos)
- POST /manifest/update to coordinator (or broadcast if we are coordinator)
- Generate thumbnails for all selected photos (async, in background)
- Close picker, return to Session screen

Use mediaLibrary.getPhotos for data. Handle permissions — if not granted, show permission request screen.
Works on both iOS and Android (expo-media-library handles platform differences).
```

---

### Step 4.4 — Photo Grid Component

```
In the Syncie project, create the reusable photo grid component used in the Session screen.

FILE: src/components/PhotoGrid.tsx
Props: {
  photos: SharedPhoto[],
  onPhotoPress: (photo: SharedPhoto) => void,
  showOwnerBadge?: boolean (default true),
  showSyncStatus?: boolean (default true),
  emptyMessage?: string,
  ListHeaderComponent?: ReactElement
}

- Uses @shopify/flash-list with numColumns: 3
- Each cell is square (screen width / 3, with 2px gaps)
- estimatedItemSize: screenWidth / 3
- keyExtractor: photo.id

FILE: src/components/PhotoGridItem.tsx
Props: { photo: SharedPhoto, onPress: () => void, size: number, showOwnerBadge: boolean, showSyncStatus: boolean }

RENDERING:
- expo-image with the photo's thumbnailUri (if available) or fullUri
- placeholder: blurhash or gray surfaceVariant background
- contentFit: 'cover'
- recyclingKey: photo.id (for FlashList recycling)

OVERLAYS:
- Owner badge (if showOwnerBadge): small colored dot in bottom-left corner, color from member's avatarColor
- Sync status indicator (if showSyncStatus):
  - 'pending': small cloud icon, warning color
  - 'thumbnail': small eye icon (preview only)
  - 'downloading': circular progress indicator (tiny)
  - 'synced': small checkmark, accent color
  - 'failed': small X, error color
- These are small (16x16) positioned in top-right corner

ON PRESS:
- Calls onPhotoPress → navigates to PhotoViewer

PERFORMANCE:
- Use React.memo to prevent unnecessary re-renders
- Use expo-image's caching (cachePolicy: 'memory-disk')
- Placeholder while loading (gray box)
```

---

### Step 4.5 — Manifest Exchange + Session Screen Tabs

```
In the Syncie project, create the manifest sync logic and build the Session Screen tabs.

FILE: src/services/syncEngine.ts

Export:
1. async sharePhotos(photos: SharedPhoto[]): Promise<void>
   - Add photos to local photosStore
   - If coordinator: broadcast manifest_updated via WebSocket
   - If member: POST /manifest/update to coordinator
   - Generate thumbnails in background for all shared photos

2. async fetchManifest(coordinatorIp: string, port: number): Promise<SharedPhoto[]>
   - GET /manifest from coordinator
   - Merge with local photosStore
   - Return new/updated photos

3. onManifestUpdate(callback: (photos: SharedPhoto[]) => void): void
   - Register listener for WebSocket manifest_updated messages
   - When received, merge into photosStore and call callback

4. getPhotoSource(photo: SharedPhoto): { ip: string, port: number } | null
   - Look up which member owns this photo
   - Return their IP and port for P2P download
   - Could return multiple sources for parallel download (future)

FILE: src/screens/SessionScreen.tsx
- Uses SessionTabs navigator (Material Top Tabs from Step 1.4)
- Header bar with: session name, member count badge, sync progress indicator
- FAB (Floating Action Button) in bottom-right: "+" icon → navigates to PhotoPicker

FILE: src/screens/tabs/AllPhotosTab.tsx
- PhotoGrid showing ALL shared photos from all members (sorted by timestamp, newest first)
- showOwnerBadge: true (see who shared each photo)
- Empty state: "No photos shared yet" + "Tap + to share your photos" message
- If there are unsynced photos: show sticky bottom bar "Save All (X photos)" button
  - On press: queue all unsynced photos for download (Phase 5)

FILE: src/screens/tabs/MySharesTab.tsx
- PhotoGrid showing only current user's shared photos
- showOwnerBadge: false
- Empty state: "You haven't shared any photos" + "Tap + to get started"
- Header shows count: "X photos shared"

FILE: src/screens/tabs/MembersTab.tsx
- FlatList of all session members
- Each member card (use MemberCard component):
  - Colored avatar circle with first letter of name
  - Member name + platform icon (Android/iOS)
  - "X photos shared" count
  - Online status: green dot if online, gray if offline
  - "(You)" label for current device
  - "(Host)" label for coordinator
- Bottom: "Leave Session" button (red, outlined) — calls sessionManager.leaveSession

FILE: src/components/MemberCard.tsx
Props: { member: Member, isCurrentDevice: boolean, isCoordinator: boolean }
- Card layout as described above
- Avatar circle: 48x48, background from member.avatarColor, white text initial
- Subtle shadow, borderRadius: lg
```

---

> [!TIP]
> **Verification after Phase 3+4:**
> - Start session on Device A → QR + PIN shown on lobby
> - Join from Device B using PIN → member appears on Device A's lobby
> - Both devices navigate to Session screen
> - Pick photos on Device B → they appear in "All Photos" tab on Device A (as metadata/thumbnails)
> - Members tab shows both devices
> - Test on **both Android and iOS simulators/devices**
