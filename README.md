# Music Island

[English](#english) · [Русский](#русский)

## English

Music Island is a client-side Fabric mod for Windows. It brings the music playing on your PC into Minecraft through Windows Media Session, with a customizable player, playback controls and synchronized lyrics.

**Minecraft 26.3 · Music Island 1.3.0-beta.1** · [Download the mod](https://github.com/zapupalu/Music-Island/releases/download/26.3/musicisland-26.3.jar) · [Source code and setup guide](https://github.com/zapupalu/Music-Island/releases/download/26.3/musicisland-26.3-source.zip) · [All releases](https://github.com/zapupalu/Music-Island/releases)

### Player HUD

- **Dynamic Island** is a compact player with cover art, title, artist, album, playback status, elapsed time, progress bar, animated bars and lyrics. Choose which elements to show and enable auto-hide if you want the player to disappear when idle.
- **Spotify-style HUD** displays a larger cover with track details, lyrics and controls. Adjust the card's size, corner radius, transparency, shadow and cover size.
- Play, pause and skip tracks through Windows media controls. When chat or the inventory is open, hover over the HUD for playback controls, lyric timing adjustments and the next lyric variant.
- Drag the player into place or choose a screen position preset. Adjust sizes, colors, fonts, opacity, glow and artwork-based colors, or use the spinning vinyl cover style.

### Lyrics and karaoke

- Show lyrics inside the player, as a separate **2D overlay**, or as **3D text in the world**. Toggle the overlays independently. Adjust placement, width, font, line count, fades and the visibility of nearby lines.
- Use line timing or word timing when available. Karaoke supports per-word highlighting, progressive fills, gradients, glow and outlines. Approximate word timing can fill in when a source has only line timing or plain text.
- Place 3D lyrics in front of you, at a fixed point in the world or in a camera-following mode. Adjust distance, rotation, size, animation and whether world geometry can hide the text. The 3D settings include camera smoothing, an elytra option and shader rendering options.
- Choose a lyric source for an individual track, switch among results or search again. Tune the timing globally, per service, per track or per display mode.

### Music services and lyric sources

| Source | What it provides |
| --- | --- |
| Windows Media Session | Track details, cover art, playback position and controls from compatible Windows players. Works without a separate Music Island login. |
| YouTube Music Desktop by th-ch | Connects to the player's local API to identify the current track. Music Island uses the track ID to look up lyrics. |
| Yandex Music | An optional connection for looking up synchronized lyrics or plain text. Playback timing comes from Windows Media Session. |
| Spotify | An optional connection using your Spotify app's Client ID for track details and timing. Lyrics come from fallback sources. |
| Local LRC, cache and LRCLIB | Use your own `config/musicisland-lyrics/Artist - Title.lrc` files, read cached results or fetch lyrics from LRCLIB. Saving new results to disk is optional. |

In automatic mode, you can give the connected service priority. If it lacks timed lyrics, Music Island checks local files, cache and LRCLIB for an available match. The source archive includes `Connections-Guide.md` with setup steps.

### 3D iPod and settings

- **3D iPod in hand** with five screen layouts for artwork, lyrics and track information. Choose the left or right hand and customize the body color, screen background, size and brightness.
- Rebind the iPod shortcuts for toggling it, switching views and controlling playback. Minecraft's Music Island keybinds also cover the HUD, lyrics overlays, karaoke timing, track changes and cinematic mode.
- Choose a glass or retro menu theme, customize its palette and preview changes in game. Import and export the menu style or the full configuration as JSON. English and Russian translations are included.

### Installation

1. Use Windows 10 or 11, Minecraft 26.3, Java 25 or newer, Fabric Loader 0.19.3 or newer and Fabric API for 26.3.
2. Place the Music Island JAR in the instance's `mods` folder. Keep one Music Island JAR per instance.
3. Press **M** to toggle the HUD. To open the settings, assign **Open Music Island Settings** under Minecraft's Music Island keybinds.

For older Minecraft versions, see [26.2](https://github.com/zapupalu/Music-Island/releases/tag/26.2) and [1.21.11](https://github.com/zapupalu/Music-Island/releases/tag/1.21.11).

---

## Русский

Music Island — клиентский Fabric-мод для Windows. Он показывает в Minecraft музыку, которая играет на компьютере, через Windows Media Session. В моде есть настраиваемый плеер, управление воспроизведением и синхронизированные тексты песен.

**Minecraft 26.3 · Music Island 1.3.0-beta.1** · [Скачать мод](https://github.com/zapupalu/Music-Island/releases/download/26.3/musicisland-26.3.jar) · [Исходники и инструкция по настройке](https://github.com/zapupalu/Music-Island/releases/download/26.3/musicisland-26.3-source.zip) · [Все релизы](https://github.com/zapupalu/Music-Island/releases)

### Плеер на экране

- **Dynamic Island** — компактный плеер с обложкой, названием трека, исполнителем, альбомом, статусом, временем, полосой прогресса, анимированными полосками и текстом песни. Можно выбрать видимые элементы и включить автоскрытие.
- **HUD в стиле Spotify** — карточка плеера с большой обложкой, данными трека, словами и кнопками управления. Настраиваются размеры, скругление, прозрачность, тень и размер обложки.
- Пауза, воспроизведение и переключение треков работают через системные медиакнопки Windows. В чате или инвентаре наведи курсор на плеер, чтобы управлять музыкой, подстроить тайминг или сменить вариант текста.
- Перетащи плеер в удобное место или выбери готовую позицию. Можно настроить размеры, цвета, шрифты, прозрачность, свечение и цвета из обложки, а также включить вращение обложки как виниловой пластинки.

### Тексты и караоке

- Показывай слова внутри плеера, отдельным **2D-текстом на экране** или **3D-текстом в мире**. Режимы можно переключать отдельно. Настраиваются позиция, ширина, шрифт, количество строк, появление и затухание текста, показ соседних строк.
- При наличии таймингов слова подсвечиваются по строкам или по словам. В караоке есть плавное заполнение, градиенты, свечение и обводка. Для текста с таймингами строк или без меток времени можно включить приблизительную подсветку слов.
- 3D-слова можно разместить перед собой, закрепить в точке мира или включить следование за камерой. Настраиваются расстояние, поворот, размер, анимация и видимость за блоками. Есть сглаживание движения, режим для полёта на элитрах и настройки отрисовки с шейдерами.
- Для отдельного трека можно выбрать источник текста, переключить вариант или повторить поиск. Сдвиг тайминга настраивается глобально, по сервису, треку или режиму отображения.

### Музыкальные сервисы и источники текстов

| Источник | Что даёт |
| --- | --- |
| Windows Media Session | Данные о треке, обложка, позиция и управление воспроизведением для совместимых плееров Windows. Отдельный вход в Music Island не требуется. |
| YouTube Music Desktop от th-ch | Мод подключается к локальному API плеера, определяет текущий трек и по его ID ищет текст. |
| Яндекс Музыка | Необязательное подключение для поиска текста с таймингами или обычного текста. Время воспроизведения берётся из Windows Media Session. |
| Spotify | Необязательное подключение через Client ID приложения Spotify для получения данных о треке и времени. Слова берутся из резервных источников. |
| Локальные LRC, кэш и LRCLIB | Можно положить свой `config/musicisland-lyrics/Исполнитель - Название.lrc`, использовать кэш или искать слова в LRCLIB. Запись новых результатов на диск отключается. |

В автоматическом режиме можно дать приоритет подключённому сервису. Если у него нет слов с таймингами, мод ищет подходящий вариант в локальных файлах, кэше и LRCLIB. Инструкция по подключению есть в файле `Connections-Guide.md` внутри архива исходников.

### 3D iPod и настройки

- **3D iPod в руке** с пятью вариантами экрана для обложки, текста и информации о треке. Можно выбрать левую или правую руку, цвет корпуса, фон экрана, размер и яркость.
- Для iPod можно переназначить клавиши включения, смены экрана и управления музыкой. В настройках управления Minecraft есть отдельные клавиши мода для HUD, текстов, синхронизации, переключения треков и кинематографического режима.
- В меню есть стеклянная и ретро-тема, настройка цветов и предпросмотр в игре. Стиль меню или весь конфиг можно импортировать и экспортировать как JSON. В моде есть русский и английский переводы.

### Установка

1. Нужны Windows 10 или 11, Minecraft 26.3, Java 25 или новее, Fabric Loader 0.19.3 или новее и Fabric API для 26.3.
2. Помести JAR Music Island в папку `mods` нужного профиля. В каждом профиле оставь один JAR Music Island.
3. Клавиша **M** переключает HUD. Чтобы открыть настройки, назначь клавишу действия «Настройки Music Island» в настройках управления Minecraft.

Для более ранних версий Minecraft доступны релизы [26.2](https://github.com/zapupalu/Music-Island/releases/tag/26.2) и [1.21.11](https://github.com/zapupalu/Music-Island/releases/tag/1.21.11).
