# Flutter Local Date & Time Clock

A Flutter clock app that reads the device's local date and time offline and refreshes every second.

**Flutter · Dart**

---

## Features

- Displays the current **day of the week**, **month name**, **day**, and **year**.
- Shows the local time converted to **12-hour format** (`HH : MM : SS`), updating every second via `Timer.periodic`.

## How It Differs from `worldTimeApp`

Unlike [worldTimeApp](https://github.com/eyas-nofal/worldTimeApp), which fetches remote city timezones over HTTP, this app runs completely **offline** using `DateTime.now()` with manual weekday and month lookup lists in `lib/main.dart`.

> **Alternate branch:** The [`solution_intl`](https://github.com/eyas-nofal/project3timeapp/tree/solution_intl) branch refactors date and 12-hour AM/PM formatting using the `intl` package's `DateFormat`.

---

## Prerequisites & Setup

### Prerequisites
- **Flutter SDK** and **Dart SDK** `^3.9.2`

### Run Locally
```bash
git clone https://github.com/eyas-nofal/project3timeapp.git
cd project3timeapp
flutter pub get
flutter run
```
