# V3 Rides 1.0: reference version
Saved 2 January 2027. Owner reports: working. (Claude did not run the app.)
Package: com.v3rides.app. Native Kotlin, Jetpack Compose, Supabase.

## Functionality
- Sign-in with three roles: passenger, rider, admin.
- Passenger: pickup and destination from saved places, 6 vehicle types, fare -/+, Cash or Wallet label, accept rider offers, cancel.
- Parcel: receiver name and phone, package size, who pays; Bike, Rickshaw, Van, Freight only.
- Rider: online switch, requests for own vehicle type, accept, counter or decline, trip steps, earnings total, new-request alert while the app runs.
- Admin: Overview (totals, live queue), People (suspend or enable users), Controls (ride, parcel, maintenance and vehicle switches).
- UI: light passenger and admin, dark rider, animations, ride history, profile.
- Live updates through Supabase Realtime with a 5-second refresh.

## Not in 1.0
Google Maps key (preview map), road routes, Places search, distance fares, real wallet or COD collection, ratings, push alerts when the app is closed.

## Restore
1. Copy `app/src` over the project's `app/src`.
2. Keep your own Gradle files and `local.properties`; they are not in this snapshot.
3. New Supabase project only: run `supabase/seed.sql`, then `supabase/controls.sql`.
Code restore does not roll back database data.

Demo accounts have weak passwords: remove them before public launch.
