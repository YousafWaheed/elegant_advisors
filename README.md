# Elegant Advisors

> **A modern, unified Flutter web application for Elegant Advisors — a premier real estate and asset advisory firm.**

## Overview

**Elegant Advisors** is a full-featured web platform built with Flutter, designed to provide a seamless experience for both clients and administrators. The application features:

- **Client Portal:** Browse premium properties, meet the team, learn about services, and contact the firm.
- **Admin Dashboard:** Manage properties, team members, site content, and view analytics.
- **Firebase Integration:** Real-time data, authentication, analytics, and storage.
- **Modern UI:** Responsive, dark-themed, and accessible design.

## Features

- Property listings with detailed pages
- Team and company information
- Contact form with local and cloud storage
- Admin login and protected dashboard
- Analytics for visitor tracking
- Content management for properties, team, and site sections
- Custom theming and branding

## Project Structure

```
lib/
	main.dart                # Unified entry point
	main_client.dart         # Client-only entry
	main_admin.dart          # Admin-only entry
	core/                    # App config, theme, constants, utils
	data/                    # Services (Firestore, Auth, Analytics, Local Storage)
	domain/                  # Data models
	presentation/            # UI: client & admin screens, routes, controllers
assets/                    # Images, fonts, and other static assets
```

## Getting Started

### Prerequisites
- [Flutter SDK](https://flutter.dev/docs/get-started/install) (3.9.2 or higher)
- [Firebase Project](https://firebase.google.com/)

### Installation
1. **Clone the repository:**
	 ```sh
	 git clone <your-repo-url>
	 cd elegant_advisors
	 ```
2. **Install dependencies:**
	 ```sh
	 flutter pub get
	 ```
3. **Configure Firebase:**
	 - Update `lib/core/config/firebase_config.dart` with your Firebase project credentials (for web, see comments in the file).
	 - Add your `firebase_options.dart` if using FlutterFire CLI.
4. **Run the app:**
	 - For unified app:
		 ```sh
		 flutter run -d chrome lib/main.dart
		 ```
	 - For client-only:
		 ```sh
		 flutter run -d chrome lib/main_client.dart
		 ```
	 - For admin-only:
		 ```sh
		 flutter run -d chrome lib/main_admin.dart
		 ```

## Usage

- **Client Portal:**
	- Home, Properties, Our Team, About Us, Contact
- **Admin Dashboard:**
	- Login, Dashboard, Manage Properties, Team, CMS, Inquiries

## Tech Stack

- **Flutter Web**
- **Firebase (Firestore, Auth, Storage, Analytics)**
- **GetX** (state management, routing)
- **Sqflite** (local storage for contact submissions)

## Folder Highlights

- `lib/core/` — App initialization, theming, constants
- `lib/data/` — Services for Firebase, analytics, local storage
- `lib/domain/` — Data models (Property, Team, Contact, etc.)
- `lib/presentation/` — UI for client and admin, routes, controllers
- `assets/` — Fonts and images

## Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

## License

This project is licensed. See the [LICENSE](LICENSE) file for details.
