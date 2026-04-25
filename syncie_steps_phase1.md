# Syncie — Step-by-Step Prompts for Gemini Pro

> [!IMPORTANT]
> Each step below is a self-contained prompt you can paste into Gemini Pro. Complete them **in order**. Each step builds on the previous one. We develop for **both Android and iOS simultaneously**.

---

## Phase 1: Foundation (5 Steps)

### Step 1.1 — Project Initialization

```
Create a new React Native Expo project called "syncie" in the current directory using Expo Dev Client (NOT Expo Go).

Requirements:
- Use `npx create-expo-app@latest ./ --template blank-typescript`
- After creation, install expo-dev-client: `npx expo install expo-dev-client`
- Update app.json with:
  - name: "Syncie"
  - slug: "syncie"
  - scheme: "syncie" (for deep linking with syncie:// URLs)
  - version: "1.0.0"
  - orientation: "portrait"
  - icon: keep default for now
  - splash: keep default for now
  - iOS bundleIdentifier: "com.syncie.app"
  - android package: "com.syncie.app"
  - plugins: ["expo-dev-client"]
  - newArchEnabled: true

- Create the full folder structure:
  src/navigation/
  src/screens/
  src/components/
  src/services/discovery/
  src/services/
  src/store/
  src/utils/
  src/hooks/
  src/theme/
  assets/fonts/
  assets/images/

- Add a .gitignore appropriate for Expo projects
- Initialize git repo

Do NOT install any other dependencies yet. Just the base project + expo-dev-client + folder structure.
```

---

### Step 1.2 — Install All Native Dependencies

```
In the Syncie Expo project, install ALL dependencies needed for the app. This app uses Expo Dev Client (not Expo Go) because it requires native modules.

Install these in groups:

GROUP 1 — Navigation:
npx expo install @react-navigation/native @react-navigation/native-stack @react-navigation/material-top-tabs react-native-screens react-native-safe-area-context react-native-pager-view

GROUP 2 — UI & Media:
npx expo install expo-image expo-media-library expo-camera expo-file-system
npm install @shopify/flash-list react-native-qrcode-skia react-native-reanimated react-native-gesture-handler

GROUP 3 — Networking (native modules):
npm install react-native-zeroconf react-native-udp react-native-tcp-socket

GROUP 4 — State & Storage:
npm install zustand react-native-mmkv

GROUP 5 — Utilities:
npx expo install @react-native-community/netinfo expo-crypto
npm install react-native-fs

Update babel.config.js to include react-native-reanimated/plugin.

Update app.json plugins array to include all required Expo plugins:
["expo-dev-client", "expo-camera", "expo-media-library"]

After installing, verify the project compiles:
- `npx expo prebuild --clean` (generates both ios/ and android/ native projects)
- Do NOT run yet, just ensure prebuild succeeds

Note: We are building for BOTH Android and iOS from day one.
```

---

### Step 1.3 — Theme & Design System

```
In the Syncie project, create the complete design system files:

FILE: src/theme/colors.ts
Export a colors object with these exact tokens:
- background: '#FAFAFA'
- surface: '#FFFFFF'
- surfaceVariant: '#F0F2F5'
- primary: '#4F46E5' (Indigo)
- primaryLight: '#818CF8'
- primaryDark: '#3730A3'
- accent: '#10B981' (Green - success/synced)
- warning: '#F59E0B' (Amber - pending/syncing)
- error: '#EF4444' (Red - failed/disconnected)
- textPrimary: '#111827'
- textSecondary: '#6B7280'
- textTertiary: '#9CA3AF'
- divider: '#E5E7EB'
- overlay: 'rgba(0,0,0,0.5)'
- memberColors: ['#4F46E5','#EF4444','#F59E0B','#10B981','#8B5CF6','#06B6D4','#F97316','#EC4899']

FILE: src/theme/typography.ts
Export typography styles using Inter font family (we'll load it later, use System font as fallback):
- h1: { fontSize: 28, fontWeight: '700', lineHeight: 34 }
- h2: { fontSize: 22, fontWeight: '700', lineHeight: 28 }
- h3: { fontSize: 18, fontWeight: '600', lineHeight: 24 }
- body: { fontSize: 16, fontWeight: '400', lineHeight: 22 }
- bodySmall: { fontSize: 14, fontWeight: '400', lineHeight: 20 }
- caption: { fontSize: 12, fontWeight: '400', lineHeight: 16 }
- pin: { fontSize: 36, fontWeight: '700', lineHeight: 44, letterSpacing: 8 }
- button: { fontSize: 16, fontWeight: '600', lineHeight: 22 }

FILE: src/theme/spacing.ts
Export spacing constants:
- xs: 4, sm: 8, md: 16, lg: 24, xl: 32, xxl: 48
- borderRadius: { sm: 8, md: 12, lg: 16, xl: 24, full: 9999 }
- hitSlop: { top: 12, bottom: 12, left: 12, right: 12 }

FILE: src/theme/index.ts
Re-export everything from colors, typography, spacing as a unified theme object.

FILE: src/utils/constants.ts
Export app-wide constants:
- APP_NAME: 'Syncie'
- APP_VERSION: '1.0'
- DEFAULT_PORT: 8734
- MULTICAST_ADDRESS: '224.0.0.167'
- MULTICAST_PORT: 53317
- MDNS_SERVICE_TYPE: '_syncie._tcp'
- API_BASE_PATH: '/api/syncie/v1'
- SCAN_INTERVAL_MS: 5000
- DISCOVERY_TIMEOUT_MS: 3000
- PIN_LENGTH: 4
- THUMBNAIL_SIZE: 200
- CHUNK_SIZE: 65536 (64KB)
```

---

### Step 1.4 — Navigation Structure

```
In the Syncie project, create the navigation structure with React Navigation.

FILE: src/navigation/RootNavigator.tsx
Create a Native Stack navigator with these screens:
- "Home" → HomeScreen (no header, full screen)
- "CreateLobby" → CreateLobbyScreen (header: "Create Session")
- "Join" → JoinScreen (header: "Join Session")
- "Session" → SessionScreen (no header)
- "PhotoPicker" → PhotoPickerScreen (modal presentation, header: "Select Photos")
- "PhotoViewer" → PhotoViewerScreen (no header, full screen, transparent)

Use these navigator options:
- screenOptions: { headerShown: false, animation: 'slide_from_right' }
- For PhotoPicker: presentation: 'modal'
- For PhotoViewer: presentation: 'transparentModal', animation: 'fade'

Define a RootStackParamList type with proper params:
- Home: undefined
- CreateLobby: { sessionName: string }
- Join: undefined
- Session: { sessionId: string }
- PhotoPicker: { sessionId: string }
- PhotoViewer: { photoId: string, sessionId: string }

FILE: src/navigation/SessionTabs.tsx
Create a Material Top Tab navigator for the Session screen with 3 tabs:
- "AllPhotos" → label "All Photos", icon: grid icon
- "MyShares" → label "My Shares", icon: share icon
- "Members" → label "Members", icon: people icon

Style the tab bar:
- backgroundColor: colors.surface
- indicatorStyle: { backgroundColor: colors.primary, height: 3, borderRadius: 2 }
- activeTintColor: colors.primary
- inactiveTintColor: colors.textTertiary
- labelStyle: typography.bodySmall with fontWeight '600'
- pressColor: colors.primaryLight + '20' (with alpha)

FILE: src/screens/ — Create placeholder screens for ALL 6 screens listed above.
Each should be a simple View with centered Text showing the screen name, using the theme colors.
Make sure each screen component is properly typed with NativeStackScreenProps.

FILE: App.tsx
Update to wrap everything in:
- SafeAreaProvider
- NavigationContainer
- RootNavigator

Make sure navigation works — tapping should navigate between screens (add temp buttons on Home for "Start Session" and "Join Session").
```

---

### Step 1.5 — Home Screen UI

```
In the Syncie project, build the Home Screen (src/screens/HomeScreen.tsx) with a polished, modern design.

DESIGN:
- Full screen, background color from theme
- Top section (60% of screen): App branding
  - App name "Syncie" in large h1 text, color: primary
  - Tagline "Share memories, not data" in bodySmall, color: textSecondary
  - A subtle animated icon/illustration area (use a simple camera + wifi icon composition with View + Text emoji for now: 📸)
  
- Bottom section (40%): Action buttons
  - "Start Session" — Large primary button (full width, rounded corners lg, backgroundColor: primary, text: white, height: 56)
    - Subtitle below button: "Create a group and share photos" in caption, textTertiary
  - "Join Session" — Secondary outlined button (full width, borderColor: primary, text: primary, height: 56)
    - Subtitle: "Scan QR or enter PIN to join" in caption, textTertiary
  - Spacing between buttons: spacing.md

- Bottom footer: "No internet needed • Photos stay in full quality" in caption, textTertiary, centered

INTERACTIONS:
- "Start Session" → show a simple TextInput modal/alert asking for session name (e.g., "Goa Trip 2026"), then navigate to CreateLobby with { sessionName }
- "Join Session" → navigate to Join screen

Use Pressable with opacity feedback for buttons. Use StyleSheet.create for all styles.
Use the theme (colors, typography, spacing) for everything — no hardcoded values.
Add subtle animations: fade-in on mount using Animated API (opacity from 0→1, translateY from 20→0, 600ms duration).
```

---

> [!TIP]
> After completing all 5 steps, verify with:
> - `npx expo prebuild --clean`
> - `npx expo run:android` (on device/emulator)
> - `npx expo run:ios` (on simulator or device)
> - Home screen should render with both buttons working navigation
