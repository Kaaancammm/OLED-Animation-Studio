# OLED Animation Studio

A browser-based editor for creating music-synchronized monochrome animations for 128×64 OLED displays and ESP32 projects.

## Features

- Import local audio, GIFs and still images; trim audio and arrange animation scenes.
- Edit timestamped lyrics, text size, position, and pulse/pop/shake effects.
- Preview animation with music, adjust synchronization and inspect the timeline.
- Export Arduino `.ino` source, GIF, video (MP4 or WebM depending on browser), WAV, PNG, and editable JSON projects.
- Offline, single-file application with a Turkish interface and an original robot demo.

## Quick start

Download `index.html` and open it in a recent Chrome or Edge browser. No installation or server is required. Click **Yeni proje** for a fresh project or use the included **Robot dansı örneği**.

## ESP32

The exported sketch targets a classic ESP32 DevKit with an I2C SSD1306 128×64 display. Install Adafruit GFX Library and Adafruit SSD1306 in Arduino IDE. For optional DFPlayer Mini playback, install DFRobotDFPlayerMini and use a supported audio file on the microSD card according to the generated sketch. Check board-specific pin assignments and voltage compatibility. Hardware playback has not been physically tested.

## Türkçe kullanım

1. `index.html` dosyasını Chrome veya Edge ile aç.
2. Ses dosyanı ve GIF'lerini ekle; başlangıç/bitiş sürelerini belirle.
3. Sözleri zaman çizelgesinde düzenle, boyut ve efekt seç.
4. Sesli ön izleme ile senkronu kontrol et.
5. Projeyi JSON olarak kaydet veya Arduino/video/GIF çıktısı al.

## Limitations

Lyrics are timed manually; automatic speech recognition is not included. Video container availability depends on the browser. Audio trimming exports WAV; check DFPlayer compatibility or convert locally as needed. Large or long animations may exceed ESP32 flash capacity. Physical hardware testing remains pending.

## Media rights

The bundled demo uses original robot artwork, example text and synthesized percussion. User-imported media is processed locally; use material you have permission to distribute when publishing exports or saved projects.
