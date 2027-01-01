# LEVELUP LIFE — Android-first Expo MVP

## Project identity
- Expo owner: `anteneeh`
- Expo slug: `levelup-life-`
- Expo project ID: `da7e5ec5-6dba-43ec-95d5-d2c61085300b`
- Android application ID: `com.leveluplife.app`

## Install and run
1. Install Node.js LTS on a computer or use a supported cloud development environment.
2. Run `npm install`.
3. Run `npx expo start`.
4. Open the project with Expo Go for a development preview.

## Android builds
- Test APK: `npx eas-cli build --platform android --profile preview`
- Production Android App Bundle: `npx eas-cli build --platform android --profile production`

On the first EAS build, follow Expo's prompts to create Android signing credentials. Keep the keystore and all passwords private. Never commit credentials or secret files to GitHub.

## Included
- Five-tab app: Home, Train, Quests, Fuel, Profile.
- RPG-style levels, XP, workout rewards and streak tracking.
- Beginner, intermediate and advanced bodyweight plans, plus an optional dumbbell plan.
- Workout-by-workout guide, progress, water logging and meal/calorie logging.
- Local persistence using AsyncStorage.
- Rest-day grace and fitness safety messaging.

## Not yet launch-complete
This is an MVP source package, not proof of a tested or published app. Before public release, test on a real Android phone, prepare a privacy policy and support contact, review nutrition/fitness claims, create store assets, and complete Google Play developer/account and policy requirements. Cloud sync, account recovery, payments/subscriptions, social leaderboards and server-side analytics are not implemented.
