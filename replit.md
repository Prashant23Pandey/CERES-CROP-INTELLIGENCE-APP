# Ceres Intelligence — Smart Farming Assistant

## Overview
An Expo React Native app (with Express backend) designed as a complete AI-powered farming assistant for farmers with low digital literacy. Features large icons, simple navigation, and visual UI.

## Architecture

### Frontend (Expo / React Native)
- **Framework**: Expo Router (file-based routing)
- **State Management**: React Context (`context/FarmContext.tsx`) + AsyncStorage for persistence
- **Styling**: React Native StyleSheet with a consistent green/earthy color palette
- **Navigation**: Tab-based (4 main tabs) + Stack screens for detail views
- **Fonts**: Inter (pre-loaded via `@expo-google-fonts/inter`)

### Backend (Express / TypeScript)
- Serves landing page and static Expo build
- Routes in `server/routes.ts`
- Port: 5000

## Screens & Routes

### Onboarding
- `app/onboarding.tsx` — Multi-step onboarding (welcome → personal → location → experience → crops → done)

### Main Tabs (`app/(tabs)/`)
- `index.tsx` — Dashboard with Farm Health Score, feature grid, quick stats
- `soil.tsx` — Soil health monitor (health, moisture, pesticide tabs)
- `chat.tsx` — AI farming assistant chatbot (inverted FlatList)
- `market.tsx` — Live crop market prices from mandis

### Detail Screens
- `leaf-scanner.tsx` — Camera-based leaf disease detection
- `weather.tsx` — 7-day forecast, weather alerts, farming advice
- `crop-tracker.tsx` — Crop growth stage tracker (Seed → Harvest)
- `tips.tsx` — Farming tips & knowledge feed
- `notifications.tsx` — Smart alerts (irrigation, weather, pest, market)
- `fertilizer.tsx` — NPK fertilizer recommendations + organic options
- `pest-warning.tsx` — AI pest risk predictions and prevention tips

## Key Files
- `context/FarmContext.tsx` — Farmer profile state (persisted in AsyncStorage)
- `constants/colors.ts` — Color theme (green & earthy agricultural palette)
- `app/_layout.tsx` — Root layout with FarmProvider, handles onboarding redirect

## Color Theme
- Primary: #2D7A4F (deep green)
- Primary Dark: #1a3d2b
- Accent: #F4A623 (golden yellow)
- Background: #F7F9F7
- Card: #FFFFFF

## Workflows
- `Start Backend`: `npm run server:dev` (port 5000)
- `Start Frontend`: `npm run expo:dev` (port 8081)

## Notes
- Onboarding is shown once (stored in AsyncStorage under `@ceres_farmer_profile`)
- All screens use `useSafeAreaInsets()` for proper device handling
- Web platform insets: 67px top, 34px bottom
- Tabs use NativeTabs with liquid glass on iOS 26+, fallback to Tabs + BlurView
