# 💰 Expense Tracker — React Native App

[![React Native](https://img.shields.io/badge/React_Native-0.73-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo_SDK_50-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

A clean, fully-functional **Expense Tracker** mobile app built with **React Native**, **Expo**, and **TypeScript**. Track daily expenses, set monthly budgets, view category-wise breakdowns, and analyze spending trends — all with local persistence via AsyncStorage.

---

## 📱 Screenshots

<table>
  <tr>
    <td align="center" width="33%">
      <b>Home (Dashboard)</b><br/>
      <sub>Summary cards, budget progress, category breakdown</sub><br/><br/>
      <img src="./assets/img/demo-img/Home Screen.jpeg" width="220" alt="Home screen" />
    </td>
    <td align="center" width="33%">
      <b>Add Expense</b><br/>
      <sub>Amount, category chips, date, notes, recurring</sub><br/><br/>
      <img src="./assets/img/demo-img/Add Expense.jpeg" width="220" alt="Add expense screen" />
    </td>
    <td align="center" width="33%">
      <b>Expense List</b><br/>
      <sub>Search, month selector, category filters</sub><br/><br/>
      <img src="./assets/img/demo-img/Expanse Screen.jpeg" width="220" alt="Expense list screen" />
    </td>
  </tr>
  <tr>
    <td align="center" colspan="3">
      <b>Reports</b><br/>
      <sub>Monthly summary, top categories, bar chart, 6-month trend</sub><br/><br/>
      <img src="./assets/img/demo-img/Report Screen v1.jpeg" width="220" alt="Reports screen" />
      &nbsp;&nbsp;
      <img src="./assets/img/demo-img/Repost Screen V2.jpeg" width="220" alt="Reports trend view" />
    </td>
  </tr>
  <tr>
    <td align="center" colspan="3">
      <b>Settings</b><br/>
      <sub>Budget limit, currency selector, data stats, clear data</sub><br/><br/>
      <img src="./assets/img/demo-img/Setting Screen V1.jpeg" width="220" alt="Settings screen" />
      &nbsp;&nbsp;
      <img src="./assets/img/demo-img/Setting Screen V2.jpeg" width="220" alt="Settings currency view" />
    </td>
  </tr>
</table>

---

## ✨ Features

- **Dashboard** — At-a-glance monthly summary with budget progress, total spent, daily average, and remaining balance
- **Add Expenses** — Quick entry with amount, category picker, date selector, notes, and recurring toggle
- **Expense List** — Search by keyword, filter by category, browse by month with swipe-to-navigate
- **Reports** — Monthly summary, top spending categories, category-wise bar breakdown, 6-month spending trend
- **Settings** — Set monthly budget limit, choose currency (INR, USD, EUR, GBP), clear all data
- **8 Categories** — Food 🍔, Transport 🚗, Shopping 🛍️, Bills 📄, Entertainment 🎮, Health 💊, Education 📚, Other 📌
- **Offline-First** — All data stored locally with AsyncStorage, no backend required
- **Clean UI** — Modern design with category accent colors, smooth navigation, and responsive layouts

---

## 📋 Screens Overview

| Screen | Tab | Description |
|--------|-----|-------------|
| **HomeScreen** | 🏠 Home | Dashboard with budget progress bar, summary cards (spent, daily avg, remaining, count), category breakdown bars, and recent expenses |
| **AddExpenseScreen** | ➕ Add | Form with large amount input, horizontal category picker, date picker, notes field, recurring switch, and save button |
| **ExpenseListScreen** | 📋 Expenses | Month selector, search bar, horizontal category filter chips, sortable expense list with delete on tap |
| **ReportsScreen** | 📊 Reports | Month selector, summary stats grid, top 3 categories ranked, full category bar chart, 6-month vertical trend chart |
| **SettingsScreen** | ⚙️ Settings | Editable budget limit, currency grid selector, data statistics, danger zone with clear data, about section |

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React Native 0.73 with Expo SDK 50 |
| Language | TypeScript (strict mode) |
| Navigation | React Navigation (Bottom Tabs + Stack) |
| State Management | React Context API with useReducer pattern |
| Persistence | AsyncStorage |
| Date Picker | @react-native-community/datetimepicker |
| Styling | React Native StyleSheet (no external UI library) |

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+)
- [Expo CLI](https://docs.expo.dev/get-started/installation/) or npx
- iOS Simulator / Android Emulator / Expo Go app on your phone

### Installation

```bash
# Clone the repository
git clone https://github.com/vivekparekh/ReactNative-ExpenseTracker.git
cd ReactNative-ExpenseTracker

# Install dependencies
npm install

# Start the development server
npx expo start
```

Then scan the QR code with **Expo Go** (Android) or the **Camera** app (iOS), or press `a` for Android emulator / `i` for iOS simulator.

---

## 📁 Project Structure

```
ReactNative-ExpenseTracker/
├── App.tsx                          # App entry point with providers
├── app.json                         # Expo configuration
├── package.json                     # Dependencies and scripts
├── tsconfig.json                    # TypeScript configuration
├── babel.config.js                  # Babel configuration
├── src/
│   ├── types/
│   │   └── index.ts                 # Expense, Category, Budget, Currency types
│   ├── data/
│   │   └── categories.ts           # Category definitions with emoji icons & colors
│   ├── context/
│   │   └── ExpenseContext.tsx       # React Context provider for global state
│   ├── hooks/
│   │   └── useExpenses.ts          # Custom hook to consume ExpenseContext
│   ├── utils/
│   │   ├── storage.ts              # AsyncStorage read/write helpers
│   │   ├── formatters.ts           # Currency & date formatting utilities
│   │   └── calculations.ts         # Totals, averages, category breakdowns, trends
│   ├── navigation/
│   │   └── AppNavigator.tsx        # Bottom tab + stack navigator setup
│   ├── screens/
│   │   ├── HomeScreen.tsx          # Dashboard with summary and recent expenses
│   │   ├── AddExpenseScreen.tsx    # Expense entry form
│   │   ├── ExpenseListScreen.tsx   # Filterable expense list
│   │   ├── ReportsScreen.tsx      # Analytics with charts and trends
│   │   └── SettingsScreen.tsx     # Budget, currency, and data management
│   └── components/
│       ├── ExpenseCard.tsx         # Individual expense display card
│       ├── CategoryPicker.tsx      # Horizontal scrollable category selector
│       ├── SummaryCard.tsx         # Metric display card (spent, avg, etc.)
│       ├── MonthSelector.tsx       # Month navigation with arrows
│       ├── CategoryBreakdown.tsx   # Horizontal bar chart per category
│       └── EmptyState.tsx          # Placeholder for empty lists
```

---

## 👤 Author

**Vivek Parekh - Senior Specialist Software Engineer**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vivek-parekh-3b11a08a/)

---

## 📄 License

**Proprietary & Confidential**

Copyright (c) 2026 Vivek. All rights reserved.

This project and its source code are the exclusive intellectual property of Vivek. Authorized personal viewing on GitHub is permitted strictly for evaluation, peer-review, and educational purposes. 

Unauthorized copying, cloning, downloading, modifying, or distributing of this software via any medium is strictly prohibited. For full legal terms, please refer to the [LICENSE](./LICENSE) file in the root directory.


<p align="center"><i><b>"Building scalable solutions today, architecting intelligent systems for tomorrow."</b></i></p>
