
# 🎵 Playlist Management System (C++)

## 📌 Overview

This is a console-based **Playlist Management System** written in C++. It allows two types of users:

* **Admin** → Can manage the playlist (add songs, reset playlist, view songs)
* **User** → Gets song recommendations based on mood, genre, and weather

The project demonstrates core **Object-Oriented Programming (OOP)** concepts such as:

* Inheritance
* Encapsulation
* Polymorphism
* Friend functions
* Class composition

---

## ⚙️ Features

### 👤 User Features

* Login with predefined credentials
* Get song recommendations based on:

  * Mood (happy, gloomy, depressed, motivated)
  * Genre (pop music, desi, comedy, fresh finds)
  * Weather (sunny, rainy, windy)

### 🔑 Admin Features

* Add new songs to playlist (max limit: 30)
* Display all songs
* Reset playlist index
* Secure login system

---

## 🧱 Class Structure

### `Playlist`

* Stores songs (array of 30)
* Displays all songs
* Friend function: `resetPlaylist()`

### `Admin`

* Adds songs to playlist
* Has special admin privileges

### `User`

* Inherits from `Person`
* Represents a general user

### `DisplayUpdate`

* Inherits from `Playlist`
* Displays songs based on categories:

  * Happy songs
  * Motivational songs
  * Night songs
  * Pop songs

### `Login`

* Handles authentication for both user and admin

### `PatternPrinter`

* Displays welcome banner

### `A`

* Main controller class
* Combines login + playlist operations

---

## 🔐 Default Credentials

| Role  | Username Format    | Password |
| ----- | ------------------ | -------- |
| User  | `<username>_108`   | 123      |
| Admin | `<username>_admin` | 321      |

---

## ▶️ How to Run

### 1. Compile the program

```bash
g++ main.cpp -o playlist
```

### 2. Run the executable

```bash
./playlist
```

---

## 🖥️ Sample Flow

### Admin

```
Enter user type: admin
Enter username: ali
Password: 321

1. Add songs
2. Display all songs
3. Reset playlist
4. Exit
```

### User

```
Enter user type: user
Enter username: sara
Password: 123

Enter mood: happy
Enter genre: desi
Enter weather: sunny

-> Recommended songs displayed
```

---

## ⚠️ Limitations

* Fixed playlist size (30 songs)
* Hardcoded login credentials
* No file storage (data resets on restart)
* Input handling may skip strings due to `cin.ignore()` placement

---

## 🚀 Possible Improvements

* Use dynamic data structures (e.g., vectors)
* Store songs in files or database
* Improve authentication system
* Add search and delete features
* Better input validation
* GUI version (Qt / SFML)

---

## 🧠 Concepts Used

* Object-Oriented Programming (OOP)
* Inheritance & Polymorphism
* Friend Functions
* Arrays & Strings
* Conditional Logic

---

## 👨‍💻 Author

Developed as a C++ OOP practice project.

