# NGO Volunteer Management — Android & iOS starter

A cross-platform Flutter application with a Flask REST API and MySQL database.
This is a runnable starter implementation, not a signed APK/IPA.

## Included features
- Volunteer and NGO account registration and login
- Browse volunteering opportunities
- NGO users can publish opportunities
- Volunteers can register for opportunities
- Volunteers can view their registered activities
- NGOs can view registrations and mark attendance
- JWT authentication and password hashing
- MySQL via Docker Compose

## Architecture
- `mobile/`: Flutter app (single codebase for Android and iOS)
- `backend/`: Flask REST API
- `docker-compose.yml`: MySQL database service

## 1. Start the database and API

Install Docker Desktop, then from this folder run:

```bash
docker compose up --build
```

API base URL:
- Android emulator: `http://10.0.2.2:5000/api`
- iOS simulator: `http://127.0.0.1:5000/api`
- Physical phone: replace the host with your computer's LAN IP address.

The API creates the database tables automatically on startup.

## 2. Create the Flutter platform folders

Install Flutter SDK, then:

```bash
cd mobile
flutter create . --platforms=android,ios
flutter pub get
```

Open `lib/main.dart` and change `apiBaseUrl` near the top if needed.
Then run:

```bash
flutter run
```

## 3. Build packages

Android APK:

```bash
flutter build apk --release
```

iOS:
- Requires macOS and Xcode.
- Open `mobile/ios/Runner.xcworkspace` in Xcode, configure a signing Team, then archive.
- Or run `flutter build ios --release` on a configured Mac.

## API routes

- `POST /api/auth/register` — `{name,email,password,role}` where role is `volunteer` or `ngo`
- `POST /api/auth/login` — `{email,password}`
- `GET /api/tasks` — list opportunities
- `POST /api/tasks` — NGO creates a task
- `POST /api/tasks/<id>/register` — volunteer registers
- `GET /api/my-registrations` — volunteer schedule
- `GET /api/tasks/<id>/registrations` — NGO views registrations
- `PATCH /api/registrations/<id>/attendance` — NGO marks attendance

## Important before public deployment
Set a strong `JWT_SECRET`, use a managed production database, enable HTTPS,
configure backups, add email verification/password reset, and review privacy
and consent requirements. The included default credentials are for local development only.
