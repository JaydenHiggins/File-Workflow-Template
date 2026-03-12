# Mobile Development Skill

## Framework Selection

| Framework | Language | Strengths | Best for |
|-----------|----------|-----------|----------|
| React Native | JavaScript/TypeScript | Huge ecosystem, shared web skills | Teams with React experience |
| Expo | JavaScript/TypeScript | Easiest start, managed workflow | MVPs, prototypes, most RN apps |
| Flutter | Dart | Consistent UI, fast rendering | Pixel-perfect custom UI |
| Native (Swift/Kotlin) | Swift/Kotlin | Best performance, full API access | Performance-critical or platform-specific apps |

**Default recommendation:** Start with Expo (managed workflow). Eject to bare React Native only if you need a native module Expo doesn't support. Start with Flutter if your team doesn't know React or you need identical UI on both platforms.

## React Native / Expo Patterns

**Navigation (React Navigation):**
```
Stack Navigator    - screen-to-screen (push/pop)
Tab Navigator      - bottom tabs
Drawer Navigator   - side menu
Nesting            - tabs inside stack, stack inside tabs
```
Keep navigation state serializable. Use deep linking from day one (it's harder to add later).

**State management:** Start with React Context + useReducer. Move to Zustand or Redux Toolkit only when context re-renders become a measurable problem.

**Platform-specific code:**
```javascript
import { Platform } from 'react-native';
const padding = Platform.OS === 'ios' ? 20 : 16;

// Or file-based: Component.ios.js / Component.android.js
```

## Mobile-Specific Concerns

**Offline support:**
- Cache critical data locally (AsyncStorage for small data, SQLite/WatermelonDB for structured data)
- Queue mutations when offline, sync when back online
- Show clear UI indicators for offline state
- Test with airplane mode regularly

**Push notifications:**
- Expo Notifications for managed workflow
- Firebase Cloud Messaging (FCM) for Android, APNs for iOS
- Always handle the case where the user denies permission
- Deep link from notifications to relevant screens

**Deep linking:**
- Configure URL scheme (`myapp://`) and universal links (`https://myapp.com/path`)
- Handle links in both cold start and warm start scenarios
- Test with: `npx uri-scheme open myapp://path --ios`

**App store guidelines (things that get you rejected):**
- Incomplete features or placeholder content
- Crashing on launch or common flows
- Requesting unnecessary permissions
- Using private APIs
- In-app purchases that bypass the store's payment system

## Performance

**Rendering:**
- Use `FlatList` (not `ScrollView`) for long lists. Set `getItemLayout` if items have fixed height.
- Avoid inline functions and objects in render (causes unnecessary re-renders)
- Use `React.memo` for expensive list items
- Profile with React DevTools and Flipper

**Images:**
- Use `react-native-fast-image` for cached, performant image loading
- Resize images server-side to match display size
- Use WebP format for smaller file sizes

**Bundle size:**
- Run `npx react-native-bundle-visualizer` to find large dependencies
- Lazy load screens with `React.lazy` or dynamic imports
- Use Hermes engine (enabled by default in new Expo/RN projects)

**Startup time:**
- Minimize work in `App.tsx` root component
- Defer non-critical initialization (analytics, feature flags) to after first render
- Use splash screen to cover loading time gracefully

## Testing

| Level | Tool | What to test |
|-------|------|-------------|
| Unit | Jest | Business logic, utilities, hooks |
| Component | React Native Testing Library | Component rendering and interaction |
| E2E | Maestro or Detox | Critical user flows on real device/emulator |

**Maestro** (recommended for E2E): YAML-based, easy to write, less flaky than alternatives.
```yaml
appId: com.myapp
---
- launchApp
- tapOn: "Sign In"
- inputText:
    id: "email-input"
    text: "test@example.com"
- tapOn: "Submit"
- assertVisible: "Welcome"
```

## Common Mistakes

- Testing only on iOS or only on Android (test both, they differ in surprising ways)
- Not handling the notch/safe area (`SafeAreaView` or `useSafeAreaInsets`)
- Hardcoding dimensions instead of using `Dimensions` or flex layout
- Ignoring keyboard avoidance (`KeyboardAvoidingView`)
- Not testing on slow devices (use low-end Android device or throttled emulator)
