# Syncie — Phase 2: Discovery & PIN Engine (7 Steps)

> [!IMPORTANT]
> Complete Phase 1 first. These steps build on the existing project structure, theme, and navigation.

---

### Step 2.1 — Utility Functions (PIN, IDs, Network)

```
In the Syncie project, create these utility files:

FILE: src/utils/generatePin.ts
- Export function generatePin(length: number = 4): string
- Generates random numeric PIN between 1000-9999 (for 4 digits)
- Uses Math.random, returns string (preserving leading zeros if length > 4)
- Export function validatePin(pin: string): boolean — checks it's exactly `length` digits, numeric only

FILE: src/utils/generateId.ts
- Export function generateSessionId(): string
- Format: "XXXX-NNNN" where XXXX is random 4-letter word from a small list of friendly words (TRIP, MEET, SNAP, SYNC, PICS, CREW, GANG, CLUB, FEST, CAMP) and NNNN is random 4-digit number
- Example output: "TRIP-4829"
- Export function generateDeviceId(): string — format: "d-" + 8 random alphanumeric chars

FILE: src/utils/networkUtils.ts
- Import NetInfo from @react-native-community/netinfo
- Export async function getLocalIpAddress(): Promise<string | null> — gets device's WiFi IP
- Export async function getSubnetPrefix(): Promise<string | null> — extracts first 3 octets (e.g., "192.168.1") from the IP
- Export async function isWifiConnected(): Promise<boolean> — checks if WiFi is active
- Export function buildSyncieUrl(ip: string, port: number, sessionId: string, pin: string): string — returns "syncie://ip:port/sessionId?pin=pin"
- Export function parseSyncieUrl(url: string): { ip: string, port: number, sessionId: string, pin: string } | null — parses the syncie:// URL format

FILE: src/utils/subnetScanner.ts
- Export async function scanSubnet(subnetPrefix: string, port: number, path: string, timeoutMs: number = 1000): Promise<Array<{ ip: string, data: any }>>
- Iterates IPs from subnetPrefix.1 to subnetPrefix.254
- For each IP, does fetch(`http://${ip}:${port}${path}`) with AbortController timeout
- Runs in batches of 20 concurrent requests to avoid overwhelming the network
- Returns array of successful responses with their IP and parsed JSON data
- Skip the device's own IP (pass it as param)

All files should be fully typed with TypeScript. Import constants from src/utils/constants.ts where applicable.
```

---

### Step 2.2 — Discovery Store (Zustand)

```
In the Syncie project, create the Zustand stores needed for discovery and sessions:

FILE: src/store/discoveryStore.ts
Using Zustand, create a store with this state and actions:

State:
- discoveredGroups: DiscoveredGroup[] (empty initially)
- isScanning: boolean (false)
- scanMethod: 'idle' | 'mdns' | 'multicast' | 'http_scan' | 'all'
- lastScanTime: Date | null
- error: string | null

Actions:
- addGroup(group: DiscoveredGroup): void — adds or updates by groupId (upsert). If group already exists, update it and refresh lastSeen
- removeGroup(groupId: string): void
- clearGroups(): void
- setScanning(scanning: boolean, method?: string): void
- setError(error: string | null): void
- pruneStaleGroups(maxAgeMs: number = 15000): void — remove groups not seen in 15 seconds

The DiscoveredGroup type (define in src/types/index.ts):
interface DiscoveredGroup {
  groupId: string;
  groupName: string;
  coordinatorName: string;
  coordinatorIp: string;
  port: number;
  memberCount: number;
  sharedPhotoCount: number;
  requiresPin: boolean;
  discoveredVia: 'mdns' | 'multicast' | 'http_scan' | 'manual';
  signalQuality: 'strong' | 'moderate' | 'weak';
  lastSeen: Date;
}

FILE: src/store/sessionStore.ts
State:
- currentSession: Session | null
- deviceId: string (generate once with generateDeviceId, persist in MMKV)
- deviceName: string (use device name from Platform, or "My Device")
- role: 'coordinator' | 'member' | null
- connectionStatus: 'disconnected' | 'connecting' | 'connected'

Actions:
- createSession(name: string): Session — generates sessionId, pin, sets role to coordinator
- joinSession(session: Partial<Session>): void
- leaveSession(): void
- addMember(member: Member): void
- removeMember(deviceId: string): void
- updateMemberStatus(deviceId: string, isOnline: boolean): void
- setConnectionStatus(status): void

Session and Member types (in src/types/index.ts):
Use exactly the interfaces from the Implementation Plan (Session, Member, SharedPhoto).

FILE: src/types/index.ts
Export ALL TypeScript interfaces: Session, Member, SharedPhoto, DiscoveredGroup.
Copy them exactly from the Implementation Plan.
```

---

### Step 2.3 — mDNS Discovery Service

```
In the Syncie project, create the mDNS discovery service using react-native-zeroconf.

FILE: src/services/discovery/mdnsDiscovery.ts

This service handles publishing and browsing Syncie groups via mDNS/Bonjour (works on both Android and iOS natively).

Export an object/class mdnsDiscovery with these methods:

1. publishService(session: Session, port: number): void
   - Uses Zeroconf.publishService to advertise:
     - type: '_syncie._tcp'
     - protocol: 'tcp'
     - domain: 'local.'
     - name: session.id (e.g., "TRIP-4829")
     - port: port
     - txt: { groupId: session.id, groupName: session.name, memberCount: session.members.length.toString(), coordinatorName: deviceName, requiresPin: 'true', sharedPhotoCount: '0' }
   
2. unpublishService(): void
   - Stops publishing/advertising

3. startBrowsing(onGroupFound: (group: DiscoveredGroup) => void): void
   - Uses Zeroconf.scan(type: '_syncie._tcp', protocol: 'tcp', domain: 'local.')
   - Listen for 'resolved' events
   - Parse the TXT record into a DiscoveredGroup object
   - Set discoveredVia: 'mdns', signalQuality: 'strong'
   - Call onGroupFound callback
   - Listen for 'remove' events to handle group disappearance

4. stopBrowsing(): void
   - Calls Zeroconf.stop()

5. cleanup(): void
   - Unpublish + stop browsing, remove all listeners

Handle errors gracefully — if Zeroconf throws (e.g., permissions), log the error and don't crash.

Import Zeroconf from 'react-native-zeroconf'. The library works on both iOS (via Bonjour) and Android (via NSD).
```

---

### Step 2.4 — Multicast UDP Discovery

```
In the Syncie project, create the multicast UDP announcement service using react-native-udp.

FILE: src/services/discovery/multicastDiscovery.ts

This sends and listens for LocalSend-style multicast UDP announcements on 224.0.0.167:53317.

NOTE: Multicast works reliably on Android. On iOS it's restricted — we'll try it but fall back to mDNS + HTTP scan. Wrap all iOS multicast calls in try-catch.

Export an object multicastDiscovery with:

1. startAnnouncing(session: Session, localIp: string, port: number): void
   - Creates a UDP socket bound to MULTICAST_PORT (53317)
   - Joins multicast group MULTICAST_ADDRESS (224.0.0.167)
   - Every 5 seconds (SCAN_INTERVAL_MS), sends this JSON to the multicast address:
     {
       "app": "syncie",
       "version": "1.0",
       "groupId": session.id,
       "groupName": session.name,
       "coordinatorName": deviceName,
       "memberCount": session.members.length,
       "ip": localIp,
       "port": port,
       "requiresPin": true,
       "sharedPhotoCount": 0,
       "announce": true
     }
   - Store the interval ID so we can stop it

2. startListening(onGroupFound: (group: DiscoveredGroup) => void): void
   - Creates a UDP socket, binds to MULTICAST_PORT
   - Joins multicast group
   - On 'message' event, parse JSON
   - Filter: only process messages where app === "syncie" and announce === true
   - Skip messages from our own device (compare IP or deviceId)
   - Convert to DiscoveredGroup with discoveredVia: 'multicast'
   - signalQuality: 'strong' (since multicast means same LAN segment)
   - Call onGroupFound

3. stopAnnouncing(): void — clear interval, close announcing socket
4. stopListening(): void — close listening socket  
5. cleanup(): void — stop both

Use constants from src/utils/constants.ts. Handle socket errors gracefully.
Import dgram from 'react-native-udp'.
```

---

### Step 2.5 — HTTP Subnet Scan Fallback + Discovery Manager

```
In the Syncie project, create the HTTP fallback scanner and the main discovery orchestrator.

FILE: src/services/discovery/httpDiscovery.ts

This is the fallback when mDNS and multicast find nothing (e.g., multicast blocked, corporate WiFi).

Export:
1. async scanForGroups(onGroupFound: (group: DiscoveredGroup) => void): Promise<void>
   - Get subnet prefix via getSubnetPrefix()
   - Get own IP via getLocalIpAddress()
   - If no subnet, throw error
   - Use subnetScanner to scan the subnet on DEFAULT_PORT, hitting API_BASE_PATH + '/info'
   - For each successful response where data.app === 'syncie':
     - Convert to DiscoveredGroup
     - discoveredVia: 'http_scan'
     - signalQuality based on response time: <200ms='strong', <500ms='moderate', else='weak'
     - Call onGroupFound

FILE: src/services/discovery/pinDiscovery.ts

Finds a specific group by PIN — user enters a PIN and we scan for it.

Export:
1. async findGroupByPin(pin: string, onGroupFound: (group: DiscoveredGroup) => void): Promise<boolean>
   - Scan subnet same as httpDiscovery
   - For each Syncie server found, check if the group info matches
   - Then attempt POST /join with the pin to verify (don't actually join, just validate)
   - Actually: just find all Syncie servers, return them, and let the UI try the PIN on join
   - Return true if at least one Syncie server found, false if none

FILE: src/services/discovery/discoveryManager.ts

Orchestrates all discovery methods. This is the main entry point.

Export:
1. startDiscovery(): void
   - Start mDNS browsing (immediate)
   - Start multicast listening (immediate)
   - Set a 3-second timer: if no groups found via mDNS/multicast, trigger HTTP subnet scan
   - All methods call discoveryStore.addGroup() when they find groups
   - Set discoveryStore.isScanning = true
   - Start a prune interval: every 10 seconds, call pruneStaleGroups()

2. stopDiscovery(): void
   - Stop all three methods
   - Clear prune interval
   - Set isScanning = false

3. startHosting(session: Session): void
   - Get local IP
   - Start mDNS publishing
   - Start multicast announcing
   - (HTTP scan is passive — our HTTP server being up is enough)

4. stopHosting(): void
   - Stop mDNS publishing
   - Stop multicast announcing

5. searchByPin(pin: string): Promise<DiscoveredGroup[]>
   - Use pinDiscovery to find groups
   - Return matching groups

6. cleanup(): void — stop everything

FILE: src/hooks/useDiscovery.ts
Custom hook that:
- Calls discoveryManager.startDiscovery() on mount
- Calls discoveryManager.stopDiscovery() on unmount
- Returns { discoveredGroups, isScanning, error } from discoveryStore
- Returns { searchByPin } function
```

---

### Step 2.6 — PIN & QR Components

```
In the Syncie project, create the PIN display, PIN input, and QR code components.

FILE: src/components/PINDisplay.tsx
Props: { pin: string }
- Shows 4 large digit boxes in a row
- Each box: 64x80, borderRadius: md, backgroundColor: surface, borderWidth: 2, borderColor: primary
- Digit inside: typography.pin style (36px, bold), color: textPrimary, centered
- Label above: "Share this PIN" in bodySmall, textSecondary
- Animated entrance: each digit fades in sequentially with 100ms stagger using Animated API
- Use StyleSheet.create, theme colors

FILE: src/components/PINInput.tsx
Props: { length?: number (default 4), onComplete: (pin: string) => void, error?: string }
- Shows `length` empty digit boxes (same style as PINDisplay but with input behavior)
- Each box: 56x64, borderRadius: md, backgroundColor: surfaceVariant
- Active box (current): borderColor: primary, borderWidth: 2
- Error state: borderColor: error, shake animation
- Uses a hidden TextInput (keyboardType: 'number-pad', maxLength: length, autoFocus: true)
- As user types, digits fill boxes left to right with scale-up animation
- When all digits entered, calls onComplete(pin)
- Backspace removes last digit with scale-down animation
- If error prop is set, show error message below in caption style, error color
- Expose a reset() method via forwardRef + useImperativeHandle

FILE: src/components/PINEntrySheet.tsx
Props: { visible: boolean, groupName: string, onSubmit: (pin: string) => void, onClose: () => void, error?: string }
- Modal bottom sheet (use React Native Modal with transparent background + overlay)
- Slides up from bottom with spring animation
- Content:
  - Handle bar at top (40x5 rounded bar, gray)
  - Title: "Enter PIN to join \"{groupName}\"" in h3 style
  - PINInput component
  - Helper text: "PIN is shown on the host's screen" in caption, textTertiary
  - "Connect" button (primary style, full width) — calls onSubmit
  - Tapping overlay calls onClose
- Uses Animated API for slide-up animation

FILE: src/components/QRCodeDisplay.tsx
Props: { value: string, size?: number (default 200) }
- Renders a QR code using react-native-qrcode-skia
- value is the syncie:// URL
- White background with padding, borderRadius: lg, shadow
- Fallback: if QR library fails, show the text URL in a copyable text box

FILE: src/components/QRScanner.tsx
Props: { onScanned: (data: string) => void, active: boolean }
- Uses expo-camera to show camera viewfinder
- Scans for QR codes (barCodeTypes: ['qr'])
- On scan, parse the syncie:// URL using parseSyncieUrl
- If valid syncie URL, call onScanned with the raw data
- Show a scanning overlay: semi-transparent dark overlay with a clear square "window" in the center (corner bracket decorations using View borders)
- Bottom text: "Point at a Syncie QR code" in body style, white
- Handle camera permissions: if not granted, show a "Camera Permission Required" message with a button to request it
- Use active prop to pause/resume scanning (prevent duplicate scans)
```

---

### Step 2.7 — Join Screen (2-Tab UI)

```
In the Syncie project, build the complete Join Screen with 2 tabs.

FILE: src/screens/JoinScreen.tsx

This is the KEY screen for joining sessions. It has 2 tabs using Material Top Tabs.

TAB 1: "Scan QR" (default tab, primary color indicator)
- Full-screen QRScanner component
- On successful scan:
  - Parse syncie:// URL to get ip, port, sessionId, pin
  - Show brief "Connecting..." overlay with spinner
  - Attempt POST /join to the coordinator (for now, just navigate to Session screen with sessionId — we'll implement the actual HTTP call in Phase 3)
  - On success: navigate to Session screen
  - On error: show error toast and keep scanning

TAB 2: "Browse + PIN" (accent color indicator)
- ScrollView with two sections:

SECTION 1 — "Nearby Groups" header
- Use useDiscovery() hook to get discoveredGroups and isScanning
- If isScanning and no groups: show scanning animation (pulsing dots or spinner) + "Scanning local network..."
- If groups found: render GroupCard for each group (create this component below)
- Pull-to-refresh: stop and restart discovery
- If no groups after scan complete: "No groups found on this network" message + suggestion to use PIN

SECTION 2 — "or connect manually" divider
- PIN Input section:
  - Label: "Enter PIN" in h3
  - PINInput component (onComplete triggers PIN search)
  - Helper: "Syncie will find the matching group" in caption
  - When PIN entered: call searchByPin(pin)
    - If found: show PINEntrySheet is NOT needed (PIN already entered), just attempt join
    - If not found: show error "No group found with this PIN"
    
- IP/Code Input section:
  - Label: "Enter IP address or session code"
  - TextInput (placeholder: "192.168.1.42 or TRIP-4829")
  - "Connect" button — attempts direct connection to IP

FILE: src/components/GroupCard.tsx
Props: { group: DiscoveredGroup, onJoin: (group: DiscoveredGroup) => void }
- Card with surface background, borderRadius: lg, shadow, padding: md
- Row 1: 📸 emoji + groupName (h3) + lock icon (🔒) if requiresPin
- Row 2: 👤 coordinatorName + " • " + memberCount + " members" in bodySmall, textSecondary
- Row 3: sharedPhotoCount + " photos shared" in caption, textTertiary
- Row 4: connection indicator dot (🟢) + "via " + discoveredVia in caption
- Right side: "Join →" button (small, primary style)
- On press Join: if requiresPin, parent shows PINEntrySheet. If open, directly join.
- Subtle press animation (scale 0.98)

FILE: src/components/NetworkScanner.tsx
Props: { groups: DiscoveredGroup[], isScanning: boolean, onJoinGroup: (group: DiscoveredGroup) => void, onRefresh: () => void }
- Renders the list of GroupCards
- Scanning state: pulsing animation + "Scanning local network..." text + progress bar
- Empty state: icon + "No groups found" + "Make sure you're on the same WiFi network" tip
- Uses FlatList for the group list

Wire everything together in JoinScreen. The actual network calls (POST /join etc.) will be placeholder functions that log and navigate — we implement real networking in Phase 3.
```

---

> [!TIP]
> **Verification after Phase 2:**
> - Create a session on Home → verify PIN is generated and displayed on CreateLobbyScreen (update it to show PINDisplay + QRCodeDisplay)
> - Open Join screen → Tab 1 should show camera (needs permission)
> - Join screen Tab 2 → should show "Scanning..." then "No groups found" (no server running yet)
> - PIN input should work: type 4 digits → triggers search
> - All of this should work on **both Android and iOS**
