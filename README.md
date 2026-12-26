# Hafıza Oyunu

**Java ile geliştirilen Android kart eşleştirme oyunu. Dört tema, farklı zorluklar ve cihazda saklanan skor geçmişi sunar.**

Bir kartı açıp eşini bulmaya çalışırken süre ve puan değişir. Oyun bittiğinde sonuç ekranından önceki skorlarla karşılaştırma yapabilirsiniz.

## Oynanış videosu

https://github.com/user-attachments/assets/bac1e9f6-5359-4c7c-b508-353be05b1206

[Orijinal kaydı indir](https://github.com/Sedarslan25/android-memory-match-game/releases/download/v1.0.0-demo/Hafiza.Oyunu.Video.mp4)

## Örnek kullanım

Bayraklar, hayvanlar, çiçekler veya meyveler arasından bir tema seçin. Aynı temayı farklı tahta düzenleriyle oynayın. Skor geçmişi için uygulama Android’in SharedPreferences özelliğini kullanır.

## Çalıştırma

Projeyi Android Studio’da JDK 17 ile açın. Gradle eşitlemesinden sonra Android 9 veya üzeri bir cihazda çalıştırın. Yeni derlemenin doğrulanması gerekiyor.

<details>
<summary>Teknik ayrıntılar ve kurulum notları</summary>

## Features

- Four card themes: flags, animals, flowers, and fruits
- Difficulty and board-configuration selection
- Card-flip and pair-matching game logic
- Elapsed-time and move-count tracking
- Correct, incorrect, and win sound effects
- Result screen and locally persisted score history with `SharedPreferences`
- Leaderboard UI using RecyclerView adapters

## Tech Stack

- Java
- Android SDK 33 (min SDK 28)
- AndroidX AppCompat, ConstraintLayout, CardView, GridLayout, Material Components
- Gradle 8.13 and Android Gradle Plugin 8.13.2

## Run Locally

1. Install Android Studio and a working JDK 17 or newer.
2. Open this folder with Android Studio.
3. Let Gradle sync the dependencies.
4. Run the `app` configuration on an Android emulator or a device running Android 9 (API 28) or newer.

</details>
