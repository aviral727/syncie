# Syncie — LAN Photo Sharing & Sync App

A mobile app that lets groups of friends sync photos over a local network — no internet, no compression, no tedious uploading. Everyone gets everyone's photos in original quality.

---

## Research: Architecture Patterns from Resilio Sync & LocalSend

### Resilio Sync — What We Adopt

| Feature | How It Works | Adopt? |
|---|---|---|
| **Multicast UDP Discovery** | Sends multicast packets to `239.192.0.0:3838` + broadcast to discover LAN peers | ✅ Yes — as secondary discovery alongside mDNS |
| **File Chunking** | Splits files into chunks; transfers in parallel from multiple sources | ✅ Yes — chunked transfers with parallel downloads |
| **Selective Sync** | Thumbnails first, full-res on demand | ✅ Yes — thumbnails before full-res |
| **P2P Mesh** | Every device can download from any other device, not just a central server | ✅ Yes — direct device-to-device photo pulls |
| **Predefined Hosts** | Manual IP:port entry when auto-discovery fails | ✅ Yes — manual IP entry as fallback |
| **Tracker Server** | Central server for WAN discovery | ❌ No — LAN-only |
| **Relay Fallback** | Routes through relay servers | ❌ No — LAN-only |

### LocalSend — What We Adopt

| Feature | How It Works | Adopt? |
|---|---|---|
| **Multicast UDP Announcement** | On app start, sends JSON to `224.0.0.167:53317` with device metadata | ✅ Yes — periodic announcements |
| **REST API for Transfer** | All file transfers via HTTP REST endpoints | ✅ Yes — clean, stateless, debuggable |
| **Session-based Transfers** | `sessionId` + per-file `token` for authorization | ✅ Yes — session-based group management |
| **HTTP Fallback Discovery** | If multicast fails, scans local IPs hitting `/api/info` | ✅ Yes — critical fallback |
| **PIN Protection** | Optional PIN on endpoints | ✅ Yes — **primary joining method** alongside QR |
| **On-the-fly TLS** | Generates self-signed certificates for HTTPS | ⚠️ Later — v1 uses HTTP on trusted LAN |

### What Syncie Combines

```mermaid
graph LR
    subgraph "From Resilio Sync"
        R1["File Chunking<br/>(parallel transfers)"]
        R2["P2P Mesh<br/>(device-to-device)"]
        R3["Thumbnails First<br/>(selective sync)"]
        R4["Multicast UDP<br/>(LAN discovery)"]
    end

    subgraph "From LocalSend"
        L1["REST API Protocol<br/>(clean HTTP endpoints)"]
        L2["Session Management<br/>(sessionId + tokens)"]
        L3["HTTP Fallback Scan<br/>(scan local IPs)"]
        L4["JSON Announcements<br/>(device metadata)"]
        L5["PIN Protection<br/>(security layer)"]
    end

    subgraph "Syncie Unique"
        S1["QR Code + PIN Joining"]
        S2["Local Server Browser UI"]
        S3["Photo-first UX<br/>(Google Photos grid)"]
        S4["Group Coordinator<br/>(manifest authority)"]
        S5["Multi-device Gallery Merge"]
    end

    R1 --> Syncie
    R2 --> Syncie
    R3 --> Syncie
    R4 --> Syncie
    L1 --> Syncie
    L2 --> Syncie
    L3 --> Syncie
    L4 --> Syncie
    L5 --> Syncie
    S1 --> Syncie
    S2 --> Syncie
    S3 --> Syncie
    S4 --> Syncie
    S5 --> Syncie
```

---

## Core Principles

| Principle | Implementation |
|---|---|
| **Zero friction** | 2 taps to create a group, 1 tap to join via scan or PIN |
| **Multiple discovery** | QR code, auto-scan (mDNS + multicast), server browser, manual PIN/IP |
| **PIN-first security** | Every group gets a 4–6 digit PIN displayed on the host; joiners enter it |
| **No internet needed** | Everything over LAN (WiFi/hotspot) |
| **Full quality** | Original resolution, no compression |
| **Minimal UI** | Google Photos-inspired clean grid layout |
| **Cross-platform** | Android + iOS from day one |

---

## Architecture Overview

### Pattern: Hybrid P2P with Coordinator (Resilio mesh + LocalSend REST)

```mermaid
graph TB
    subgraph "Device A — Coordinator"
        A_App["Syncie App"]
        A_HTTP["HTTP Server :8734"]
        A_mDNS["mDNS Service<br/>_syncie._tcp"]
        A_MCast["Multicast Beacon<br/>224.0.0.167:53317"]
        A_Gallery["Photo Gallery"]
    end
    
    subgraph "Device B — Member"
        B_App["Syncie App"]
        B_HTTP["HTTP Server :8734"]
        B_Scanner["Discovery Scanner<br/>(mDNS + HTTP + QR + PIN)"]
        B_Gallery["Photo Gallery"]
    end
    
    subgraph "Device C — Member"
        C_App["Syncie App"]
        C_HTTP["HTTP Server :8734"]
        C_Scanner["Discovery Scanner"]
        C_Gallery["Photo Gallery"]
    end
    
    A_mDNS -.->|"mDNS Browse"| B_Scanner
    A_mDNS -.->|"mDNS Browse"| C_Scanner
    A_MCast -.->|"UDP Multicast"| B_Scanner
    A_MCast -.->|"UDP Multicast"| C_Scanner
    
    A_HTTP <-->|"REST API"| B_App
    A_HTTP <-->|"REST API"| C_App
    B_HTTP <-->|"P2P Photo Pull"| C_App
    B_HTTP <-->|"P2P Photo Pull"| A_App
    C_HTTP <-->|"P2P Photo Pull"| A_App
    C_HTTP <-->|"P2P Photo Pull"| B_App
```

**How it works:**
1. **Coordinator creates a group** → publishes via mDNS + UDP multicast + generates **PIN** + displays QR
2. **Members discover the group** via 4 methods (see Discovery section)
3. **Members join** by entering the PIN (from screen or QR) — PIN validates the connection
4. **Coordinator manages the group manifest** (who joined, what's shared)
5. **Photo transfers are P2P** — Device B pulls directly from Device C's HTTP server
6. **Each device runs an HTTP server** serving its own photos via REST endpoints

---

## Discovery & Connection System

This is Syncie's key differentiator. Inspired by LocalSend and Resilio, we provide **multiple ways to discover and join**, all converging on PIN-based authentication, organized into **2 clean tabs**:

```mermaid
flowchart TD
    Start["User taps 'Join Session'"] --> JoinScreen["Join Screen — 2 Tabs"]
    
    JoinScreen --> Tab1["Tab 1: Scan QR"]
    JoinScreen --> Tab2["Tab 2: Browse + Enter PIN"]
    
    Tab1 -->|"Scans QR containing<br/>IP + port + PIN"| AutoJoin["Auto-connect<br/>(PIN embedded in QR)"]
    
    Tab2 --> BrowseSection["Top: Server Browser<br/>(auto-discovered groups)"]
    Tab2 --> PINSection["Bottom: Enter PIN / IP<br/>(manual connection)"]
    
    BrowseSection -->|"User taps a group"| SelectGroup["Group selected"]
    SelectGroup -->|"Requires PIN"| PINPrompt["Enter PIN dialog"]
    SelectGroup -->|"Open group"| DirectJoin["Auto-connect"]
    
    PINSection -->|"User enters PIN"| FindByPIN["Scan LAN for matching PIN"]
    PINSection -->|"User enters IP"| FindByIP["Direct connect to IP"]
    
    AutoJoin --> Connected["POST /join → Connected!"]
    PINPrompt --> Connected
    DirectJoin --> Connected
    FindByPIN --> Connected
    FindByIP --> Connected
    
    style Tab1 fill:#4F46E5,color:#fff
    style Tab2 fill:#10B981,color:#fff
```

### Method 1: QR Code Scan (Fastest — 1 tap)

The QR code encodes **everything needed to connect**, including the PIN:

```
syncie://192.168.1.42:8734/TRIP-4829?pin=4821
```

- Joiner scans → instant connection, no PIN prompt needed
- **Best for:** In-person, devices are physically close

### Method 2: Browse Network (Visual — like Resilio/LocalSend)

A real-time server browser showing **all Syncie groups on the LAN**, combining results from three auto-discovery sub-methods:

**2a. mDNS Browse (primary — like Bonjour)**
```
Service Type: _syncie._tcp
TXT Record: { groupId, groupName, memberCount, coordinatorName, requiresPin }
```

**2b. Multicast UDP Listen (secondary — LocalSend pattern)**
```json
// Coordinator broadcasts every 5 seconds to 224.0.0.167:53317:
{
  "app": "syncie",
  "version": "1.0",
  "groupId": "TRIP-4829",
  "groupName": "Goa Trip 2026",
  "coordinatorName": "Avi's Phone",
  "memberCount": 3,
  "ip": "192.168.1.42",
  "port": 8734,
  "requiresPin": true,
  "announce": true
}
```

**2c. HTTP Subnet Scan (fallback — LocalSend legacy mode)**
- If mDNS and multicast return zero results after 3 seconds
- Scans local subnet (e.g., `192.168.1.1–254`) on port `8734`
- Hits `GET /api/syncie/v1/info` on each IP
- **Slow but reliable** — works even when multicast is blocked

**"Browse + Enter PIN" Tab UI (unified):**
```
┌─────────────────────────────────────────┐
│  Browse + Enter PIN                     │
│                                         │
│  ── Nearby Groups ──                   │
│  🔍 Scanning local network...           │
│  ━━━━━━━━━━░░░░░░░░░░  (scanning)      │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │  📸 Goa Trip 2026           🔒  │    │
│  │  👤 Avi's Pixel • 3 members    │    │
│  │  47 photos shared              │    │
│  │  🟢 via mDNS                   │    │
│  │                     [ Join → ]  │    │
│  └─────────────────────────────────┘    │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │  📸 Birthday Party              │    │
│  │  👤 Mom's iPhone • 5 members    │    │
│  │  12 photos shared               │    │
│  │  🟢 via WiFi • Open            │    │
│  │                     [ Join → ]  │    │
│  └─────────────────────────────────┘    │
│                                         │
│  ── or connect manually ──             │
│                                         │
│  Enter PIN                              │
│  ┌───┐ ┌───┐ ┌───┐ ┌───┐               │
│  │   │ │   │ │   │ │   │               │
│  └───┘ └───┘ └───┘ └───┘               │
│  Syncie will find the matching group    │
│                                         │
│  Enter IP address or session code       │
│  ┌─────────────────────────────────┐    │
│  │ 192.168.1.42 or TRIP-4829       │    │
│  └─────────────────────────────────┘    │
│                     [ Connect ]         │
└─────────────────────────────────────────┘
```

The tab scrolls naturally — **discovered groups at the top**, **manual entry at the bottom**. If no groups are found, the manual PIN/IP section is more prominent.

When user taps "Join" on a PIN-protected group → **PIN entry bottom sheet** slides up:

```
┌─────────────────────────────────────────┐
│                                         │
│   Enter PIN to join "Goa Trip 2026"     │
│                                         │
│   ┌───┐ ┌───┐ ┌───┐ ┌───┐              │
│   │ 4 │ │ 8 │ │ 2 │ │ 1 │              │
│   └───┘ └───┘ └───┘ └───┘              │
│                                         │
│   PIN is shown on the host's screen     │
│                                         │
│          [ Connect ]                    │
└─────────────────────────────────────────┘
```

**PIN-scan flow:** When a user enters a PIN in the manual section, Syncie scans the subnet for all Syncie servers, then checks which one has a matching PIN by hitting `GET /api/syncie/v1/info` and attempting `POST /join` with the PIN.

---

## PIN System Design

> [!IMPORTANT]
> The PIN is a **core feature**, not just optional security. It serves dual purpose: **authentication** (proving you're intended to join) and **identification** (finding the right group when multiple exist on the same network).

### PIN Generation
- **Format:** 4-digit numeric code (e.g., `4821`) — easy to say aloud across the room
- **Generated by:** Coordinator on session creation
- **Uniqueness:** Random within 1000–9999 range; if multiple groups exist on same LAN, each gets a unique PIN
- **Display:** Large, prominent on the host's lobby screen
- **Embedded in QR:** `syncie://192.168.1.42:8734/TRIP-4829?pin=4821`

### PIN Flow

```mermaid
sequenceDiagram
    participant Host as Host Device
    participant Joiner as Joining Device
    
    Note over Host: Creates session → PIN: 4821
    Host->>Host: Display PIN prominently
    Host->>Host: Publish mDNS + Multicast
    
    alt QR Scan (PIN embedded)
        Joiner->>Host: Scanned QR containing PIN
        Joiner->>Host: POST /join { pin: "4821", ... }
        Host-->>Joiner: 200 OK → Connected
    else Browse Network → Tap Group
        Joiner->>Host: GET /info (discovered via scan)
        Host-->>Joiner: Group info (requiresPin: true)
        Note over Joiner: PIN dialog appears
        Joiner->>Host: POST /join { pin: "4821", ... }
        Host-->>Joiner: 200 OK → Connected
    else Manual PIN Entry
        Note over Joiner: User types "4821"
        Joiner->>Joiner: Scan subnet for Syncie servers
        Joiner->>Host: POST /join { pin: "4821", ... }
        Host-->>Joiner: 200 OK → Connected
    end
    
    alt Wrong PIN
        Joiner->>Host: POST /join { pin: "9999", ... }
        Host-->>Joiner: 403 Forbidden
        Note over Joiner: "Wrong PIN" error shown
    end
```

### Host Lobby Screen (PIN prominent)

```
┌─────────────────────────────────────────┐
│              Syncie                     │
│                                         │
│        ┌─────────────────┐              │
│        │                 │              │
│        │   [QR CODE]     │              │
│        │                 │              │
│        └─────────────────┘              │
│                                         │
│   ── or share this PIN ──              │
│                                         │
│        ┌───┐┌───┐┌───┐┌───┐            │
│        │ 4 ││ 8 ││ 2 ││ 1 │            │
│        └───┘└───┘└───┘└───┘            │
│                                         │
│   "Goa Trip 2026" • TRIP-4829          │
│                                         │
│   ── Connected Members ──             │
│   🟢 Avi's Pixel (you)                 │
│   🟢 Rohit's iPhone                    │
│   🟢 Priya's OnePlus                   │
│                                         │
│         [ Start Sharing → ]             │
└─────────────────────────────────────────┘
```

---

## Networking Protocol Design (REST API)

All communication uses **HTTP REST endpoints** (LocalSend-inspired).

### Base URL
```
http://<device-ip>:8734/api/syncie/v1
```

### Endpoint Summary

| Method | Endpoint | Purpose | Inspired By |
|---|---|---|---|
| `GET` | `/info` | Device/group info (discovery) | LocalSend `/api/localsend/v2/info` |
| `POST` | `/register` | Respond to multicast announcement | LocalSend `/api/localsend/v2/register` |
| `POST` | `/join` | Join a group (with PIN) | Syncie original |
| `POST` | `/leave` | Leave a group | Syncie original |
| `GET` | `/manifest` | Get full photo manifest | Resilio manifest concept |
| `POST` | `/manifest/update` | Announce new shared photos | Resilio manifest concept |
| `POST` | `/prepare-upload` | Prepare to receive photos (metadata) | LocalSend `/prepare-upload` |
| `POST` | `/upload` | Transfer photo binary | LocalSend `/upload` |
| `GET` | `/photo/:id` | Pull a photo (P2P download) | Resilio P2P pull |
| `GET` | `/photo/:id/thumbnail` | Get photo thumbnail | Resilio selective sync |
| `POST` | `/cancel` | Cancel a transfer session | LocalSend `/cancel` |
| `WS` | `/ws` | Real-time manifest updates | Syncie original |

### Key Endpoint Details

#### `GET /info` — Device Discovery
```json
// Response
{
  "app": "syncie",
  "version": "1.0",
  "deviceId": "d-a1b2c3",
  "deviceName": "Avi's Pixel",
  "deviceType": "mobile",
  "platform": "android",
  "port": 8734,
  "group": {
    "groupId": "TRIP-4829",
    "groupName": "Goa Trip 2026",
    "memberCount": 3,
    "isOpen": true,
    "requiresPin": true,
    "sharedPhotoCount": 47
  }
}
```

#### `POST /join` — Join a Group (PIN-authenticated)
```json
// Request
{
  "deviceId": "d-x9y8z7",
  "deviceName": "Rohit's iPhone",
  "platform": "ios",
  "port": 8734,
  "pin": "4821"        // ← Required if group has PIN
}

// Response (200 OK)
{
  "sessionId": "sess-abc123",
  "group": {
    "groupId": "TRIP-4829",
    "groupName": "Goa Trip 2026",
    "members": [
      { "deviceId": "d-a1b2c3", "name": "Avi's Pixel", "ip": "192.168.1.42", "port": 8734, "sharedCount": 15 },
      { "deviceId": "d-x9y8z7", "name": "Rohit's iPhone", "ip": "192.168.1.55", "port": 8734, "sharedCount": 0 }
    ],
    "manifest": { /* current shared photo manifest */ }
  }
}

// Response (403 Forbidden — wrong PIN)
{
  "error": "invalid_pin",
  "message": "The PIN you entered is incorrect"
}
```

#### `GET /photo/:id` — P2P Photo Pull (Resilio-style)
```
GET /api/syncie/v1/photo/ph_001?quality=full
→ Returns: binary stream (chunked transfer encoding)
→ Headers: Content-Type, Content-Length, X-Syncie-Checksum

GET /api/syncie/v1/photo/ph_001?quality=thumbnail
→ Returns: compressed JPEG thumbnail (~200x200, <10KB)
```

### Transfer Flow

```mermaid
sequenceDiagram
    participant A as Device A (Coordinator)
    participant B as Device B (Member)
    participant C as Device C (Member)
    
    Note over A: Creates session, PIN: 4821
    Note over A: Publishes mDNS + Multicast
    
    B->>A: GET /info (discovered via scan)
    A-->>B: Group info (requiresPin: true)
    B->>A: POST /join { pin: "4821" }
    A-->>B: Session info + manifest
    A-->>C: WS: "Device B joined"
    
    Note over B: User selects 15 photos to share
    
    B->>A: POST /manifest/update (15 photo metadata)
    A-->>B: 200 OK
    A-->>C: WS: manifest_updated (15 new photos)
    
    Note over C: Auto-downloads thumbnails first
    
    C->>B: GET /photo/ph_001?quality=thumbnail (P2P!)
    B-->>C: Thumbnail binary (10KB)
    
    Note over C: User taps "Save All" — full-res download
    
    C->>B: GET /photo/ph_001?quality=full (P2P direct!)
    B-->>C: Full photo stream (4.5MB, chunked)
```

### Transfer Optimizations (from Resilio)

1. **Thumbnails first** — Grid shows low-res previews instantly; full-res on demand
2. **Parallel downloads** — Pull from multiple peers simultaneously
3. **Chunked streaming** — Large photos use chunked transfer encoding; connection drops resume from last chunk
4. **SHA-256 verification** — Each photo has a hash; verify integrity after transfer
5. **Transfer prioritization** — Thumbnails → visible grid photos → background batch

---

## Data Models

### Session
```typescript
interface Session {
  id: string;              // "TRIP-4829"
  name: string;            // "Goa Trip 2026"  
  createdAt: Date;
  coordinatorId: string;   // device ID of the creator
  members: Member[];
  status: 'lobby' | 'active' | 'ended';
  pin: string;             // 4-digit PIN (always generated)
  isOpen: boolean;         // accepting new members
}
```

### Member
```typescript
interface Member {
  deviceId: string;
  name: string;            // device name or user-entered name
  platform: 'android' | 'ios';
  ipAddress: string;
  port: number;
  isOnline: boolean;
  sharedPhotoCount: number;
  avatarColor: string;     // auto-assigned color for badges
  lastSeen: Date;
}
```

### SharedPhoto
```typescript
interface SharedPhoto {
  id: string;
  ownerId: string;         // deviceId of the person who shared it
  ownerName: string;
  filename: string;
  fileSize: number;
  width: number;
  height: number;
  mimeType: string;
  timestamp: Date;
  sha256?: string;         // file hash for dedup + verification
  thumbnailUri?: string;   // cached locally after first fetch
  fullUri?: string;        // set after full download
  syncStatus: 'pending' | 'thumbnail' | 'downloading' | 'synced' | 'failed';
}
```

### DiscoveredGroup (for Server Browser)
```typescript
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
  signalQuality: 'strong' | 'moderate' | 'weak'; // based on response time
  lastSeen: Date;
}
```

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| **Framework** | React Native + Expo (Dev Client) | Cross-platform, existing expertise |
| **Device Discovery** | `react-native-zeroconf` (mDNS/Bonjour) | Standard network discovery, handles both iOS & Android |
| **Multicast UDP** | `react-native-udp` | LocalSend-style multicast announcements |
| **HTTP Server** | `react-native-http-bridge` or custom via `react-native-tcp-socket` | Serve photos + REST API from device |
| **HTTP Client** | `fetch` / `axios` | Pull photos from peers |
| **Photo Access** | `expo-media-library` | Access device gallery with pagination |
| **Image Rendering** | `expo-image` + `@shopify/flash-list` | High-perf grid with caching & recycling |
| **File System** | `react-native-fs` | Read/write photos, chunk streaming |
| **QR Codes** | `react-native-qrcode-skia` + `expo-camera` | Create/join groups instantly |
| **WebSocket** | Custom over `react-native-tcp-socket` | Real-time manifest updates |
| **State Management** | Zustand | Lightweight, minimal boilerplate |
| **Local Storage** | `react-native-mmkv` | Fast key-value storage for session data |
| **Navigation** | React Navigation (Material Top Tabs + Stack) | Google Photos-style swipe tabs |
| **Network Info** | `@react-native-community/netinfo` | WiFi state, subnet info for HTTP scanning |

> [!IMPORTANT]
> This app **cannot run in Expo Go** — it requires native modules (TCP sockets, zeroconf, UDP). We'll use **Expo Dev Client** (`expo-dev-client`) with local builds via `npx expo run:android` / `npx expo run:ios`.

---

## Screen-by-Screen Breakdown

### 1. Home Screen
- App logo ("Syncie") + tagline ("Share memories, not data")
- Large **"Start Session"** button (primary action)
- **"Join Session"** button (secondary) → opens Join screen
- Recent sessions history (optional, below fold)

### 2. Session Lobby (Host View) — PIN Prominent
- **Large QR code** (scannable by others, contains PIN)
- **Large PIN display** (4 oversized digits — "Tell your friends this PIN")
- Session name and code (e.g., "Goa Trip 2026" • TRIP-4829)
- Connected members list with animated slide-in
- Device count indicator ("3 connected")
- "Start Sharing" transitions to Session View

### 3. Join Screen — **2-Tab Discovery** (Key Feature)

**Tab 1: "Scan QR"** (default)
- Full-screen camera viewfinder with QR detection
- Auto-connects on valid QR scan (PIN embedded in QR)

**Tab 2: "Browse + Enter PIN"**
- **Top section — Server Browser:** Real-time list of discovered groups on LAN
  - Combines mDNS + multicast + HTTP scan results
  - Each group card shows: name, coordinator, member count, PIN indicator
  - One-tap join → PIN entry bottom sheet (if protected)
  - Pull-to-refresh + auto-refresh every 5s
  - "Scanning..." animation while discovering
- **Bottom section — Manual Entry:** Visible below the group list (scrollable)
  - Large PIN input (4 digit boxes) — scans LAN for matching group
  - IP address / session code text field as fallback
  - Connect button

### 4. Session View (Main Screen) — Core of the app
- **Tab 1: "All Photos"** — Combined grid of everyone's shared photos
- **Tab 2: "My Shares"** — Photos you've selected to share
- **Tab 3: "Members"** — Connected members, their share count, online status
- FAB → "Add Photos" (opens photo picker)
- "Save All" button (sticky bottom bar when unsaved photos exist)
- Sync progress indicator in top bar

### 5. Photo Picker (Full-screen overlay)
- Grid of all device photos (paginated, `expo-media-library`)
- Multi-select with animated checkmarks
- Album filter dropdown
- Counter badge ("12 selected")
- "Share Selected" button

### 6. Photo Viewer (Full-screen)
- Pinch-to-zoom, swipe to navigate
- Owner name + timestamp overlay
- "Save to Gallery" button
- Share to other apps

---

## Design System

### Color Palette

| Token | Value | Usage |
|---|---|---|
| `background` | `#FAFAFA` | Main background |
| `surface` | `#FFFFFF` | Cards, elevated surfaces |
| `surfaceVariant` | `#F0F2F5` | Secondary surfaces |
| `primary` | `#4F46E5` | Primary actions (Indigo) |
| `primaryLight` | `#818CF8` | Hover/secondary emphasis |
| `primaryDark` | `#3730A3` | Pressed states |
| `accent` | `#10B981` | Success, synced status |
| `warning` | `#F59E0B` | Pending, syncing |
| `error` | `#EF4444` | Failed, disconnected |
| `textPrimary` | `#111827` | Main text |
| `textSecondary` | `#6B7280` | Secondary text |
| `textTertiary` | `#9CA3AF` | Hints, captions |
| `divider` | `#E5E7EB` | Borders, separators |

### Member Colors (auto-assigned)
```
#4F46E5, #EF4444, #F59E0B, #10B981, #8B5CF6, #06B6D4, #F97316, #EC4899
```

### Typography
- **Font:** Inter (from Google Fonts)
- **Headings:** 700 weight
- **Body:** 400 weight
- **Captions:** 400 weight, 12px

---

## Project Structure

```
syncie/
├── app.json
├── App.tsx
├── src/
│   ├── navigation/
│   │   ├── RootNavigator.tsx         # Stack: Home → Lobby → Session
│   │   └── SessionTabs.tsx           # Material Top Tabs within Session
│   │
│   ├── screens/
│   │   ├── HomeScreen.tsx            # Start/Join session
│   │   ├── CreateLobbyScreen.tsx     # QR code + PIN display + waiting room
│   │   ├── JoinScreen.tsx            # 2-tab: Scan QR / Browse + Enter PIN
│   │   ├── SessionScreen.tsx         # Main session with tabs
│   │   ├── PhotoPickerScreen.tsx     # Gallery picker overlay
│   │   └── PhotoViewerScreen.tsx     # Full-screen photo view
│   │
│   ├── components/
│   │   ├── PhotoGrid.tsx             # Reusable photo grid (FlashList)
│   │   ├── PhotoGridItem.tsx         # Individual grid cell
│   │   ├── MemberCard.tsx            # Connected member display
│   │   ├── GroupCard.tsx             # Discovered group card (Server Browser)
│   │   ├── PINDisplay.tsx            # Large PIN display (host lobby)
│   │   ├── PINInput.tsx              # PIN entry with 4 digit boxes
│   │   ├── PINEntrySheet.tsx         # Bottom sheet PIN prompt (join flow)
│   │   ├── QRCodeDisplay.tsx         # QR code generator
│   │   ├── QRScanner.tsx             # Camera-based QR reader
│   │   ├── NetworkScanner.tsx        # Server browser scanning UI
│   │   ├── ConnectionStatus.tsx      # Online/offline indicator
│   │   ├── SyncProgress.tsx          # Download progress bar
│   │   ├── SignalIndicator.tsx       # Signal quality display
│   │   └── FAB.tsx                   # Floating action button
│   │
│   ├── services/
│   │   ├── discovery/
│   │   │   ├── mdnsDiscovery.ts      # mDNS publish/browse via zeroconf
│   │   │   ├── multicastDiscovery.ts # UDP multicast announce/listen
│   │   │   ├── httpDiscovery.ts      # HTTP subnet scan fallback
│   │   │   ├── pinDiscovery.ts       # Scan LAN for matching PIN
│   │   │   └── discoveryManager.ts   # Orchestrates all methods
│   │   ├── httpServer.ts             # Local HTTP server (REST API)
│   │   ├── httpClient.ts             # Fetch photos from peers
│   │   ├── syncEngine.ts             # Orchestrates manifest + transfers
│   │   ├── transferQueue.ts          # Download queue with priorities
│   │   ├── pinManager.ts             # PIN generation + validation
│   │   ├── mediaLibrary.ts           # Expo media library wrapper
│   │   └── websocket.ts              # Real-time manifest updates
│   │
│   ├── store/
│   │   ├── sessionStore.ts           # Zustand: session state
│   │   ├── photosStore.ts            # Zustand: shared photos manifest
│   │   ├── discoveryStore.ts         # Zustand: discovered groups list
│   │   └── settingsStore.ts          # Zustand: user preferences
│   │
│   ├── utils/
│   │   ├── generateId.ts             # Short readable session codes
│   │   ├── generatePin.ts            # Random 4-digit PIN generation
│   │   ├── networkUtils.ts           # Get local IP, subnet, check WiFi
│   │   ├── subnetScanner.ts          # IP range iteration for HTTP scan
│   │   ├── fileUtils.ts              # Photo read/write helpers
│   │   └── constants.ts              # Ports, timeouts, multicast addr
│   │
│   ├── hooks/
│   │   ├── useDiscovery.ts           # Hook for combined discovery
│   │   ├── useSession.ts             # Hook for session management
│   │   ├── useSyncStatus.ts          # Hook for sync progress
│   │   └── useNetworkInfo.ts         # Hook for WiFi/network state
│   │
│   └── theme/
│       ├── colors.ts
│       ├── typography.ts
│       └── spacing.ts
│
├── assets/
│   ├── fonts/
│   └── images/
└── plugins/                          # Expo config plugins if needed
```

---

## Resolved Decisions

| Decision | Answer |
|---|---|
| **PIN on QR scan?** | **No** — QR encodes IP+port+PIN, auto-connects instantly without separate PIN entry |
| **PIN on Browse join?** | **Yes** — always required. Host displays PIN, joiner must enter it |
| **Platform Priority** | **Android-first** — develop both platforms, test only on Android for now |
| **Hotspot Mode** | **Yes** — must work over WiFi hotspot (one phone as AP) and normal shared WiFi |
| **Media Types** | **Photo + Video** in v1 — both supported from day one |

---

## Phased Development Roadmap

### Phase 1: Foundation (Week 1)
- Expo project setup with dev client
- Navigation structure (Stack + Tabs)
- Home screen UI
- Theme/design system (colors, typography, spacing)
- Install and configure native dependencies

### Phase 2: Discovery & PIN Engine (Week 2)
- mDNS discovery service (publish + browse via `react-native-zeroconf`)
- Multicast UDP announcements (via `react-native-udp`)
- HTTP subnet scanning fallback
- PIN generation + validation service
- PIN-based LAN scanning (find group by PIN)
- Discovery manager (orchestrates all methods)
- Server Browser UI (Browse Network tab)
- PIN entry UI (large digit boxes, bottom sheet)
- QR code generation and scanning

### Phase 3: Networking Core (Week 3)
- Local HTTP server with REST API endpoints
- Session creation, joining (with PIN), leaving
- WebSocket for real-time manifest updates
- Member management (online/offline tracking)

### Phase 4: Photo Engine (Week 4)
- Photo gallery access (`expo-media-library`)
- Photo picker with multi-select
- Photo grid with FlashList + expo-image
- Manifest exchange protocol
- Thumbnail generation and caching

### Phase 5: Sync & Transfer (Week 5)
- P2P photo pull (GET /photo/:id)
- Transfer queue with priority (thumbnails first)
- Progress tracking (per-photo + overall)
- Save-to-gallery functionality
- SHA-256 verification
- Resume interrupted transfers

### Phase 6: Polish (Week 6)
- Full-screen photo viewer with pinch-to-zoom
- Animations and transitions
- Error handling and edge cases
- Connection recovery / reconnection
- Battery and performance optimization

---

## Verification Plan

### Automated Tests
- Unit tests for: PIN generation/validation, manifest merge, ID generation, subnet scanner, discovery orchestration
- Integration tests for HTTP server REST endpoints (especially `/join` with PIN)
- Component tests for PINInput, PINDisplay, GroupCard, NetworkScanner

### Manual Verification
- **PIN test:** Create session → verify PIN displayed → join from second device using PIN only
- **QR test:** Create and join via QR code (PIN embedded)
- **Server Browser test:** See group appear in Browse Network tab, join with one tap + PIN
- **Discovery test:** Verify mDNS, multicast, and HTTP scan all find the same group
- **PIN-scan test:** Enter PIN on joining device → verify it finds the right group
- **Wrong PIN test:** Enter wrong PIN → verify 403 error and retry
- **2-device test:** Share photos both ways, verify P2P transfer
- **3+ device test:** Full group scenario with varied photo counts
- **Hotspot test:** One phone as hotspot, others connected
- **Large batch:** 50+ photos, mixed sizes (1MB–15MB each)
- **Kill test:** Force-close one device mid-transfer, verify resume
- **Multicast-blocked test:** Disable multicast, verify HTTP fallback works

---

## Open Questions

> [!WARNING]
> **Multicast on iOS:** iOS restricts multicast heavily. For v1, we'll use mDNS (native via Bonjour) + HTTP fallback on iOS, multicast only on Android.

> [!NOTE]
> **Display names:** Auto-use device name for v1. Can add custom names later.
