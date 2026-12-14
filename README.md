# chat template

https://github.com/user-attachments/assets/864ca10c-be94-4c45-8e98-a71bff7a0042

a starter for building an ai chat app with [expo](https://expo.dev) and [expo router](https://docs.expo.dev/router/introduction/). ships with iOS 26 liquid glass support, a responsive web ui, and runs on iOS, android, and web from a single codebase.

## features

- **liquid glass** -- glassmorphic prompt composer, navigation bars, and toolbar buttons on iOS 26 via `expo-glass-effect`
- **web-first sidebar** -- collapsible sidebar with radix context menus, dropdown menus, and tooltips for a desktop-grade web experience
- **streaming messages** with throttled ~30fps updates, markdown rendering (code blocks, tables, inline formatting), and shimmer loading states
- **platform-adaptive layouts** -- native gesture-driven drawer on iOS/Android, sidebar + inset content panel on web
- **dark mode** -- automatic light/dark theme using oklch design tokens in tailwind css v4
- **native ui controls** -- swiftui model picker menu, toolbar buttons, and haptic feedback on iOS
- **keyboard-aware** -- prompt input stays above the keyboard with `react-native-keyboard-controller`
- **virtualized chat** -- performant scrolling with `@legendapp/list` and reanimated-powered scroll-to-bottom button

## tech stack

| layer      | technology                                                                                                              |
| ---------- | ----------------------------------------------------------------------------------------------------------------------- |
| framework  | expo sdk 55, react native 0.83, react 19                                                                                |
| navigation | expo router (file-based) with typed routes, [legend list](https://legendapp.com/open-source/list/) for virtualized chat |
| styling    | tailwind css v4 via [uniwind](https://uniwind.dev/) + `tailwind-merge`                                                  |
| native ui  | `@expo/ui` (swiftui), `expo-symbols`, `expo-haptics`, `expo-glass-effect`                                               |
| web ui     | radix ui (context menu, dropdown menu, tooltips), lucide icons                                                          |
| markdown   | custom ast renderer with `mdast-util-from-markdown` + `react-syntax-highlighter`                                        |
| animations | `react-native-reanimated`, `react-native-gesture-handler`                                                               |

## getting started

### environment variables

copy `.env.example` to `.env` and fill in the values:

```bash
cp .env.example .env
```

| variable              | description                                                                                                                                                    |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ANTHROPIC_API_KEY`   | your [anthropic api key](https://console.anthropic.com/settings/keys). used by the server-side chat api route (`app/api/chat+api.ts`) via `@ai-sdk/anthropic`. |
| `EXPO_PUBLIC_MOCK_AI` | set to `1` to use mock streaming responses instead of calling the anthropic api. useful for ui development without an api key.                                 |

### install & run

```bash
# Install dependencies
bun install

# Start the dev server
bun start

# Run on a specific platform
bun run ios
bun run android
bun run web
```

> requires [bun](https://bun.sh) and the [expo cli](https://docs.expo.dev/get-started/installation/). for iOS, you'll need xcode and a simulator or device.

## customization

### theme

edit `global.css` to change the design tokens. colors use oklch for perceptual uniformity across light and dark modes. the `@theme` block maps css variables to tailwind classes:

```css
--app-background  ->  bg-background
--app-foreground  ->  text-foreground
--app-muted       ->  bg-muted
--app-border      ->  border-border
/* etc. */
```

### chat backend

the template ships with mock streaming responses in `app/index.tsx`. replace `mockStreamResponse` with your api integration -- the streaming architecture (`createStreamingStore` + throttled token callback) is ready for real llm apis.

### database

i recommend using convex, which you can setup in a single command:

```
npx eas-cli@latest integrations:convex:connect
```

pair this with [better-auth](https://labs.convex.dev/better-auth/framework-guides/expo) for authentication. convex also has support for expo notifications: [learn more](https://www.convex.dev/components/push-notifications).

## license

this template was made for https://agent.expo.dev and is made freely available under the mit license.
