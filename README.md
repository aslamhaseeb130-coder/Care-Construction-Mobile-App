# Care-Construction-Mobile-App
Flutter app for construction contractors to manage sites, workers, attendance, wages, material purchases and profit &amp; loss. Data is stored locally on Android.
Care Construction

An Android app for construction contractors to manage sites, workers, attendance, wages, material purchases and business finances in one place. Built with Flutter and Dart.

Features

Dashboard

Overview of sites, workforce and business finances
Today's attendance and recent site purchases

Sites and projects

Add, edit and delete construction sites and track their progress
Search, filter, sort and favourite projects

Labour and attendance

Manage workers, their trades, daily wages and assigned sites
Mark attendance as Present, Half day or Absent
Record wage payments and review outstanding balances

Site purchases

Record materials, rates and suppliers for each site
Purchases are automatically counted as expenses

Finance and analytics

Income and expense ledger in Pakistani rupees (Rs.)
Profit and loss by site
Charts and period summaries

Studio workspace

Arrange text, icon and gradient cards on a canvas and save them to a project

Settings

Dark mode, accent colour, blur intensity, motion and haptic feedback
Reset to the sample demo data

Data is saved locally on the device, and the app does not request internet permission.

Tech Stack
Flutter and Dart
provider for state management
shared_preferences for local storage
intl for date and number formatting
uuid for record IDs
Installation

Requires Android 7.0 (API 24) or later.

Download app-release.apk from the repository's Releases page.
Open it on your Android device and allow installation from that source if asked.
Build from Source

With the Flutter SDK installed, run these in the project folder:

bash
flutter pub get
flutter run
flutter build apk --release
Project Structure
lib/
├── main.dart
├── core/        # Shared glass-style widgets
├── features/    # Dashboard, projects, operations, studio, settings
├── models/      # App and construction data models
├── services/    # Local storage
└── state/       # Providers
Developer

Haseeb
