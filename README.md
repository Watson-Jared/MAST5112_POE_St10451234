# Chef's Menu App

![React Native](https://img.shields.io/badge/React_Native-0.74-61DAFB?logo=react&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-SDK_51-000020?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.1-3178C6?logo=typescript&logoColor=white)

A multi-screen mobile app built with React Native and Expo that lets a chef build and manage a restaurant menu. Dishes can be added, deleted and filtered by course, and the home screen shows live average prices for each course.

Built for **MAST5112 (Mobile Application Scripting)**, Portfolio of Evidence, 2024.

> **Note:** all of the code is on the **`master`** branch. The `main` branch only contains a placeholder README.
>
> ```bash
> git clone https://github.com/Watson-Jared/chefs-menu-app.git
> cd chefs-menu-app
> git checkout master
> ```

---

## Features

- **Add dishes:** enter a name, description, course (Starter, Main or Dessert) and price. The Submit button stays disabled until name, description and price are filled in.
- **Delete dishes:** remove a dish by entering its ID.
- **Filter by course:** pick a course and see only the matching dishes.
- **Live statistics:** the home screen shows the total number of dishes and the average price per course, recalculated automatically whenever the menu changes.
- **Stack navigation:** four screens (Home, Chef, Delete, Filter) connected with React Navigation.

## Screens

| Screen | Purpose |
|---|---|
| **Home** | Lists every dish, shows the total dish count and the Starter, Main and Dessert average prices. Links to the Chef and Filter screens. |
| **Chef** | Form for adding a new dish (text inputs, a course picker and a numeric price field). Links to the Delete screen. |
| **Delete** | Removes a dish by its ID and lists the current menu. |
| **Filter** | Course picker that shows only the dishes in the chosen course. |

## How it works

Each dish is a typed object:

```ts
type menu = {
  id: Number;
  name: string;
  description: string;
  course: 'Starter' | 'Main' | 'Dessert';
  price: string;
}
```

- **State:** the menu is held in a `useState` array on the Home screen. The array and its setter are passed to the other screens through navigation params, so every screen edits the same list.
- **IDs:** a new dish gets the highest existing ID plus one, so IDs stay unique even after deletions (see the changelog).
- **Averages:** a `useEffect` hook that depends on the dish array totals the prices per course and divides by the number of dishes in that course, returning 0 for an empty course to avoid dividing by zero.
- **Filtering and deleting:** both use `Array.filter`, which returns a new array so React re-renders correctly.

## Tech stack

| | |
|---|---|
| Framework | React Native 0.74 with Expo SDK 51 |
| Language | TypeScript |
| Navigation | React Navigation (stack navigator) |
| UI | React Native core components, `@react-native-picker/picker` |
| Other | `react-native-gesture-handler`, `react-native-toast-message`, `react-native-web` |

## Getting started

**Prerequisites:** [Node.js](https://nodejs.org/) (LTS) and npm. To run on a phone, install the Expo Go app.

```bash
# 1. Install dependencies
npm install

# 2. Start the development server
npx expo start
```

Then choose how to run it:

- press `w` to open it in the browser
- press `a` or `i` to open an Android emulator or iOS simulator
- scan the QR code with Expo Go on your phone

The same commands are available as npm scripts: `npm start`, `npm run android`, `npm run ios` and `npm run web`.

## Project structure

```
.
├── App.tsx            # All screens, navigation and styles
├── app.json           # Expo configuration
├── assets/            # App icon, adaptive icon, splash screen and favicon
├── babel.config.js
├── package.json
└── tsconfig.json
```

## Known limitations and next steps

- Menu data is stored in memory only, so it resets when the app reloads. Persisting it with `AsyncStorage` would fix this.
- Dishes are deleted by typing their ID, but IDs are not shown on screen. Showing the ID, or adding a delete button on each dish, would be a better experience.
- Layouts use fixed widths and offsets, which suit the web or a tablet width. Making them responsive would improve the phone experience.
- Price is stored as a string and shown without formatting. Storing it as a number and formatting it to two decimal places would be cleaner.

## Changelog

- Added an `id` to the dish type so individual dishes can be deleted reliably.
- Added the average price calculation per course.
- Added the course filter screen.
- Added the delete screen.

## Author

**Jared Watson**, Computer and Information Sciences student, Emeris (IIE MSA)
[LinkedIn](https://www.linkedin.com/in/jared-watson-704426317/) · [GitHub](https://github.com/Watson-Jared)
