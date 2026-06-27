# 🎵 Spotify Extractor

A lightweight Python application that extracts detailed Spotify track, album, artist, and playlist information using the **Spotipy** library (Spotify Web API wrapper).

This project is useful for fetching Spotify metadata without manually browsing the Spotify application.

---

## ✨ Features

* 🎵 Extract track information
* 📀 Retrieve album details
* 👤 Fetch artist information
* 📋 Read playlist metadata
* ⚡ Fast and lightweight
* 🔑 Uses Spotify's official Web API through Spotipy

---

## 🛠️ Built With

* Python 3
* Spotipy
* Spotify Web API

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/thatcoolcoder1/spotify-extractor.git

cd spotify-extractor
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

or install Spotipy manually

```bash
pip install spotipy
```

---

## 🔑 Spotify API Setup

This project requires Spotify API credentials.

1. Visit the Spotify Developer Dashboard.
2. Create a new application.
3. Copy your:

   * Client ID
   * Client Secret

Set them as environment variables or update the configuration in the project.

Example:

```python
CLIENT_ID = "your_client_id"
CLIENT_SECRET = "your_client_secret"
```

---

## 🚀 Usage

Run the application:

```bash
python main.py
```

Follow the prompts to extract Spotify data.

---

## 📁 Project Structure

```
spotify-extractor/
│
├── main.py
├── requirements.txt
├── README.md
└── ...
```

---

## Example Output

```
Song Name : Blinding Lights
Artist    : The Weeknd
Album     : After Hours
Duration  : 3:20
Release   : 2020-03-20
Popularity: 95
```

---

## Requirements

* Python 3.9+
* Spotipy
* Spotify Developer API credentials
* Internet connection

---

## Future Improvements

* Export metadata to CSV/JSON
* Download album artwork
* Playlist analytics
* GUI version
* Batch extraction
* Command-line arguments

---

## Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Open a Pull Request

---

## License

This project is licensed under the MIT License.

---

## Acknowledgements

* Spotipy
* Spotify Web API
* Python Community

---

⭐ If you found this project useful, consider giving it a star!
