# Gym Membership with Roles

A Flutter app where members manage a gym plan and admins manage the gym, on Firebase. Final project for a mobile computing course.

## What it does

**Members** sign in with email or Google, read the news, request a Silver, Gold or Platinum plan, and see its status and benefits.

**Admins** publish news, edit what each plan includes, browse members a page at a time, and cancel a membership.

Everyone can switch between light and dark, and the app remembers the choice.

## How it is built

The role is stored with the user in Firestore. After sign-in the app reads it and opens the matching home screen.

```
lib/
  services/    AuthService, FirestoreService, and the theme that is remembered
  screens/     login, register, member and admin home, profile
  widgets/     bottom navigation, the video behind the sign-in form
```

- The member list loads 20 people at a time and falls back to cached data when the phone is offline.
- Cancelling a membership updates both the membership and the copy of its status on the user, so the two agree.

## Run it

```sh
flutter pub get
flutter run
```

The app is set up for its own Firebase project. To use yours, run `flutterfire configure` and give one user the role `admin` in Firestore.
