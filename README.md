# MyFitness

A calorie and nutrition tracker for Android, iOS and the web, with Indian food built in. Inside the app it is called NutraScan.

![Home screen with the day's calories, and the food search](docs/screenshot.png)

## What it does

- Log meals from a built-in food list (roti, dal, dosa, paneer, chicken curry and more), with calories, protein, carbs and fat
- Daily goals worked out from your age, height, weight, activity level and target
- Water, weight, sleep, supplements and workouts
- Step count from the phone's sensor
- Progress charts, streaks and achievements
- Light and dark themes

Everything you log is stored on the device. If you set up Firebase sign-in, account details go to Firebase.

## What is still a demo

- **Food scan:** the camera and review screens work, but no vision model is connected. The scan returns one of a few sample meals.
- **AI coach:** replies come from fixed rules that use your remaining calories and protein, not from an AI model.
- **PDF report:** the weekly report shows sample numbers.

## Run it

You need a recent Node.js LTS version.

```sh
git clone https://github.com/kampitojha/MyFitness.git
cd MyFitness
npm install
npx expo start
```

Press `w` to open it in the browser, or scan the QR code with Expo Go on your phone.

Sign-in works offline by default, with accounts saved on the device. To use Firebase instead, add the `EXPO_PUBLIC_FIREBASE_*` values listed in `src/config/firebase.ts` to a `.env` file.

## Built with

Expo SDK 57 (React Native), TypeScript, Expo Router, NativeWind, Zustand, TanStack Query and Reanimated.
