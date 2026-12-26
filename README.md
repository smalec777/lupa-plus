<p align="center"><img src="logo.png" width="112" alt="Logo Lupa+"></p>
<h1 align="center">Lupa+</h1>
<p align="center">Lupa w telefonie z Androidem, która nie gaśnie sama. Działa, dopóki jej nie zamkniesz.</p>
<p align="center"><b><a href="../../releases/latest">Pobierz najnowszą wersję</a></b> · <a href="#english">English</a></p>

## Co potrafi

- **Nie wyłącza się po chwili bezczynności.** Ekran i aparat działają, dopóki Lupa+ jest na ekranie. Gdy aparat się zatrzyma, program sam uruchamia go ponownie.
- **Duże powiększenie:** dwa razy większe niż powiększenie cyfrowe samego aparatu, najwyżej 16×. Zmienisz je suwakiem, dwoma palcami albo przyciskami głośności, a podwójne dotknięcie włącza największe.
- **Szybka ostrość:** Lupa+ mierzy wyraźność tego, co widać na ekranie, i gdy obraz się rozmyje, od razu każe aparatowi ostrzyć. Możesz też dotknąć wybranego miejsca albo zablokować ostrość.
- **Stabilizacja** obrazu, który drży w ręce.
- **Zatrzymanie obrazu:** zatrzymany obraz można dalej powiększać i przesuwać.
- **Zapis zdjęcia** do Galerii: dokładnie to, co widać na ekranie, w tym samym powiększeniu, tylko bez przycisków.
- **Kolory ułatwiające czytanie:** większy kontrast, czarno-białe, negatyw, żółte na czarnym, czarne na żółtym.
- **Wygładzanie** ziarna, które widać przy dużym powiększeniu.
- **Latarka i jasność.**
- **Kafelek w szybkich ustawieniach** telefonu otwiera lupę z każdego miejsca. Dodasz go przy edycji kafelków.
- **Języki:** polski, angielski, niemiecki, hiszpański, francuski, rosyjski i rumuński. Program sam wybiera język telefonu.

## Jak wygląda

<p align="center"><img src="zrzuty/etykieta.jpg" width="24%" alt="Drobny druk na opakowaniu powiększony 6 razy, pod nim suwak powiększenia i cztery przyciski z ikonami"> <img src="zrzuty/kolory.jpg" width="24%" alt="Ten sam druk jako żółte litery na czarnym tle, panel ukryty"> <img src="zrzuty/tabliczka.jpg" width="24%" alt="Tabliczka zasilacza z włączoną latarką i otwartymi ustawieniami obrazu"> <img src="zrzuty/angielski.jpg" width="24%" alt="Ta sama tabliczka, program po angielsku"></p>

<p align="center"><sub>Przyciski są prawdziwe, a obraz pod lupą to narysowany przykład, nie zdjęcie z aparatu. / The controls are real; the magnified picture is a drawn example, not a camera photo.</sub></p>

## Instalacja

Potrzebny jest telefon z Androidem 8.0 lub nowszym i tylnym aparatem.

1. Pobierz na telefonie plik `Lupa-….apk` z [najnowszego wydania](../../releases/latest).
2. Otwórz go i pozwól na instalowanie z tego źródła. Telefon może zaproponować skanowanie, bo aplikacja nie pochodzi ze Sklepu Play.
3. Przy pierwszym uruchomieniu zezwól na używanie aparatu.

Nową wersję instaluje się na starą, ustawienia zostają. Numer zainstalowanej wersji widać po dotknięciu koła zębatego, u góry ustawień po prawej. Lupa+ nie ma dostępu do internetu, więc sama nie sprawdza aktualizacji. Jeśli masz konto na GitHubie, możesz włączyć powiadomienia: „Watch” → „Custom” → „Releases”.

APK jest zawsze podpisany tym samym kluczem, odcisk certyfikatu SHA-256:

```
5edc080199d5273d6ad5d003baf1a4000a4aab7479f70cb5cdc173a031daec49
```

## Prywatność

Lupa+ nie ma uprawnienia do internetu, więc nie może niczego wysłać. Nie ma kont, reklam ani statystyk. Obraz z aparatu widać tylko na ekranie, a zdjęcie powstaje dopiero po naciśnięciu „Zapisz” i trafia do albumu „Lupa” w telefonie. Android 8 i 9 pyta wtedy o dostęp do pamięci, nowsze wersje nie.

## Gdy coś nie działa

- **Obraz jest ciemny przy słabym świetle:** włącz latarkę albo przesuń jasność. Aparat trzyma pełną liczbę klatek, żeby szybko ostrzyć.
- **Obraz jest nieostry z bliska:** odsuń telefon i zwiększ powiększenie. Aparaty zwykle nie ostrzą bliżej niż około 10 cm.
- **Lupa gaśnie po naciśnięciu przycisku zasilania lub przejściu do innej aplikacji:** tak musi być, bo Android nie pozwala wtedy używać aparatu. Po powrocie obraz wraca sam.
- **Inny kłopot:** opisz go w zakładce [Issues](../../issues). Przytrzymaj palec na liczbie powiększenia w lewym górnym rogu, a pojawi się okienko z danymi aparatu. Zrzut ekranu z tym okienkiem bardzo pomaga, zwłaszcza na innym modelu telefonu.

Tłumaczenia nie były sprawdzane przez osoby, dla których to język ojczysty. Poprawki są mile widziane w [Issues](../../issues).

## To repozytorium

Są tu tylko gotowe pliki do pobrania; kod źródłowy nie jest publiczny. Składniki innych autorów: [LICENCJE.md](LICENCJE.md).

---

<a name="english"></a>
## English

Lupa+ is a magnifier for Android phones that does not switch itself off: the screen and camera stay on until you close it. It magnifies up to twice the camera’s own digital zoom (16× at most), refocuses as soon as the visible image blurs, steadies an image shaking in your hand, freezes the image so you can look around in it, saves exactly what you see (without the buttons) to the Gallery, and has high-contrast color modes, grain smoothing, a flashlight, tap to focus, a focus lock and a Quick Settings tile. The interface is in English, Polish, German, Spanish, French, Russian and Romanian and follows the phone’s language.

**[Download the latest version](../../releases/latest)** on your phone, open the APK and allow installing from this source. You need Android 8.0 or newer and a rear camera.

Lupa+ has no internet permission, so it cannot send anything anywhere, and it does not check for updates by itself. To see the installed version number, tap the gear; it is at the top right of the settings. There are no accounts, ads or tracking.

If the image is blurry up close, move the phone further away and zoom in more. If something does not work on your phone, open an [issue](../../issues). To show the camera diagnostics, press and hold the zoom number in the top left corner; a screenshot of them helps a lot. Translation fixes are welcome too.

This repository holds ready builds only; the source code is not public.
