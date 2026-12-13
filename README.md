# Exam-Game (العب و أدرس)

[![Flutter CI](https://github.com/abdlla7/Exam-Game/actions/workflows/flutter.yml/badge.svg)](https://github.com/abdlla7/Exam-Game/actions/workflows/flutter.yml)
![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Flame](https://img.shields.io/badge/Engine-Flame%201.29-FF5722)

A 2D educational action game built with **Flutter** and the **Flame** game engine, where players answer quiz questions to earn ammunition and survive waves of enemies.

---

## Key Features

- **Flame 2D Game Loop:** Custom `FlameGame` (`MyGame`) managing `Player`, `Enemy`, `Slime`, `Bullet`, `EnemyBullet`, `Gun`, and `EnemySpawner` components with collision detection and sprite animations.
- **Quiz-to-Ammo Mechanic:** `QuestionArea` integrates educational questions directly into gameplay — correct answers grant ammo while wrong answers trigger reactive audio feedback.
- **Reactive Audio:** Sound effects (`correct.mp3`, `wrong.mp3`, `laser.mp3`) powered by `flame_audio` and `audioplayers`.
- **Win / Game Over Overlays:** Dedicated `GameOverScreen` handling victory and defeat flows cleanly with lifecycle guards.

---

## Project Structure

```text
lib/
├── main.dart                 # App entrypoint & route configuration
├── start_screen.dart         # Arabic landing screen
├── main_game_screen.dart     # Flame GameWidget + QuestionArea layout
├── mygame.dart               # Core FlameGame & lifecycle management
├── question_area.dart        # Interactive quiz widget
├── components/               # Player, Gun, Bullet, Enemy, Slime, Spawner
└── overlays/                 # GameOverScreen overlay
```

---

## Getting Started

1. **Install dependencies:**
   ```bash
   flutter pub get
   ```
2. **Run static analysis & tests:**
   ```bash
   flutter analyze
   flutter test
   ```
3. **Run the game:**
   ```bash
   flutter run
   ```
