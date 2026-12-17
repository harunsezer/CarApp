# AutoMarket (Kotlin + Jetpack Compose)

A used-car buy / sell app.

## Run
1. Android Studio -> File > Open -> select the `CarApp` folder.
2. Wait for Gradle sync (internet needed the first time).
3. Choose an emulator / phone and press Run.

## Features
- Login / create account (username + password, SHA-256 + salt, stored on device); every user has own favorites and ads
- Market: search by brand / model / city, filter by body type (Sedan, SUV, Hatchback, Pickup), sort by newest or price
- Favorites tab (heart button)
- Car detail page: price, year, mileage, fuel, transmission, body type, color, description, seller
- "Contact seller" opens the phone dialer with the seller's number
- Sell tab: form with validation, publishes your own ad
- My Ads tab: mark as sold / available, delete
- Car pictures are drawn in code (Canvas), no image files needed; adaptive launcher icon
- Light and dark theme

## Tech
Kotlin, Jetpack Compose (Material 3), Navigation Compose, ViewModel (MVVM), Gson, SharedPreferences.
minSdk 26, targetSdk 34, AGP 8.5.2, Kotlin 2.0.21, Gradle 8.7.
