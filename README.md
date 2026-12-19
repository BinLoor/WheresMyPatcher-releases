<p align="center">
  <img src="docs/logo.png" alt="Where's MyPatcher — created by BinLoor" width="640">
</p>

<p align="center"><b><a href="#english">English</a> · <a href="#русский">Русский</a></b></p>

---

## English

**Where's MyPatcher** builds 64-bit versions of the old Where's My Water / Water 2 / Perry / Mickey games
and their spin-offs (Holiday, Valentine, Summer, Featuring XYY, XiYangYang),
so they run on modern 64-bit-only phones (arm64, Android 14+).
The game's original 32-bit ARM code runs inside a 64-bit app through a built-in translation layer.

This repository is the **official page for the Where's MyPatcher project**, 
as is the website [beinglorebound.org/&#8288;wheresmypatcher/](https://www.beinglorebound.org/wheresmypatcher/). 

The source code is not published.

### Download

Get the latest `WheresMyPatcher_<version>_win64.zip` from **[Releases](../../releases/latest)** or on the website **[beinglorebound.org](https://www.beinglorebound.org/wheresmypatcher/)**.

1. Unpack the archive and run `Where's MyPatcher.exe` (keep the `runtime` and `app` folders next to it).
2. Drop the game's APK onto the window and press **Patch**.
3. Uninstall the old game from your phone and install the new `<name>_arm64.apk`.

Also works on Linux/macOS with Java 17+: `java -jar app/patcher.jar`

### Stay safe

- **Download only from this page or from [beinglorebound.org](https://www.beinglorebound.org/wheresmypatcher/).** Copies uploaded anywhere else may be modified.
- **Check the SHA-256** of the archive. Each release lists it; it must match:
  - Windows (PowerShell): `Get-FileHash .\WheresMyPatcher_<version>_win64.zip`
  - Linux / macOS: `sha256sum WheresMyPatcher_<version>_win64.zip`
- **Don't use pre-patched APKs from other people.** Patch the APK of your own game yourself.

### License

MIT, see [LICENSE](LICENSE). Third-party components and their licenses: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

Not affiliated with or endorsed by Disney, Creature Feep or Kongregate; game names are used only to describe compatibility.
Game files (APKs) are not distributed here.

With great love for Disney, Creature Feep and the Where's My Water series.

---

## Русский

**Where's MyPatcher** создаёт 64-битные версии старых игр Where's My Water / Water 2 / Perry / Mickey
и спецвыпусков (Holiday, Valentine, Summer, Featuring XYY, XiYangYang),
чтобы они работали на современных телефонах (только arm64, Android 14+).
Исходный 32-битный ARM-код игры выполняется внутри 64-битного приложения встроенной прослойкой.

Этот репозиторий — **официальная страница загрузки проекта Where's MyPatcher**, 
как и сайт [beinglorebound.org/&#8288;wheresmypatcher/](https://www.beinglorebound.org/wheresmypatcher/). 
Исходный код не публикуется.

### Скачать

Свежий `WheresMyPatcher_<версия>_win64.zip` — в разделе **[Releases](../../releases/latest)** или на сайте **[beinglorebound.org](https://www.beinglorebound.org/wheresmypatcher/)**.

1. Распакуйте архив и запустите `Where's MyPatcher.exe` (папки `runtime` и `app` должны лежать рядом).
2. Перетащите APK игры в окно и нажмите **«Пропатчить»**.
3. Удалите старую версию игры с телефона и установите новый `<имя>_arm64.apk`.

Работает и в Linux/macOS с Java 17+: `java -jar app/patcher.jar`

### Безопасность

- **Скачивайте только отсюда или с сайта [beinglorebound.org](https://www.beinglorebound.org/wheresmypatcher/).** Копии, выложенные где-то ещё, могут быть изменены.
- **Проверяйте SHA-256** архива. Он указан в каждом релизе и должен совпадать:
  - Windows (PowerShell): `Get-FileHash .\WheresMyPatcher_<версия>_win64.zip`
  - Linux / macOS: `sha256sum WheresMyPatcher_<версия>_win64.zip`
- **Не берите готовые пропатченные APK у других людей.** Патчите APK своей игры сами.

### Лицензия

MIT, см. [LICENSE](LICENSE). Сторонние компоненты и их лицензии: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

Проект не связан с Disney, Creature Feep или Kongregate и не одобрен ими; названия игр используются только для указания совместимости.
Файлы игр (APK) здесь не распространяются.

С огромной любовью к Disney, Creature Feep и серии игр Where's My Water.
