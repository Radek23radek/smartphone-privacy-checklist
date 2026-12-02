# 📱 Checklista Prywatności Smartfona i OPSEC (2026 — PL)

> Praktyczna, konkretna checklista ograniczania śledzenia na **Androidzie, iPhonie i GrapheneOS** bez straszenia i bez lania wody.  
> Autor: **[Radosław Zwolan](https://radoslawzwolan.com/about-us)** — twórca poradnika **[„Czy Twój telefon Cię szpieguje? Jak wielkie korporacje i rządy śledzą każdy Twój ruch”](https://radoslawzwolan.com/b/PNwjB)** (ISBN `978-83-984806-0-4`).

🌐 Inne języki: [🇬🇧 English](../README.md) | [🇳🇱 Nederlands](checklist-nl.md) | [🇪🇸 Español](checklist-es.md)

---

## 🔍 1. Audyt na start (5 minut)

- [ ] **Usuń aplikacje, których nie używasz** — każda zbędna aplikacja to dodatkowe uprawnienia, biblioteki reklamowe (SDK) i połączenia w tle. *Aplikacja, której nie ma na telefonie, niczego nie wyśle.*
- [ ] **Android:** Sprawdź `Ustawienia → Zabezpieczenia i prywatność → Prywatność → Panel prywatności` (kto używał lokalizacji, kamery i mikrofonu w ostatnich 24h–7 dniach).
- [ ] **iPhone:** Włącz `Ustawienia → Prywatność i ochrona → Raport prywatności aplikacji` oraz sprawdź `Kontrolę bezpieczeństwa`.

📖 *Szczegółowy poradnik:* [Jak sprawdzić, czy telefon Cię szpieguje i wyłączyć śledzenie w tle na Androidzie i iPhonie (2026)](https://radoslawzwolan.com/blog/blog-pl/jak-sprawdzic-czy-telefon-cie-szpieguje-wylaczyc-sledzenie-w-tle)

---

## 🤖 2. Zwykły Android (15 minut)

- [ ] **Menedżer uprawnień:** Zmień *Lokalizację* z „Zawsze” na „Tylko podczas używania” lub „Nie zezwalaj”. Wyłącz **Używaj dokładnej lokalizacji** dla pogody i sklepów.
- [ ] **Identyfikator reklamowy (AAID):** `Prywatność → Reklamy → Usuń identyfikator wyświetlania reklam`.
- [ ] **Ukryte skanowanie Wi-Fi i Bluetooth:** `Lokalizacja → Usługi lokalizacyjne` → wyłącz **Skanowanie Wi-Fi** i **Skanowanie Bluetooth**.
- [ ] **Prywatny DNS:** `Sieć i internet → Prywatny DNS` → wpisz `dns.quad9.net`.
- [ ] **Wyłącz 2G:** `Sieć i internet → Karty SIM → Zezwalaj na 2G` → **WYŁĄCZ** (utrudnia ataki fałszywymi stacjami bazowymi / IMSI-catcherami).
- [ ] **Konto Google i Gemini:** Przejrzyj `myactivity.google.com`, wyłącz **Oś czasu** w Mapach Google oraz zapisywanie aktywności w aplikacji Gemini.

---

## 🍎 3. iPhone / iOS (15 minut)

- [ ] **Śledzenie między aplikacjami:** `Prywatność i ochrona → Śledzenie` → wyłącz **Pozwalaj aplikacjom prosić o śledzenie**.
- [ ] **Ważne miejsca:** `Usługi lokalizacji → Usługi systemowe → Ważne miejsca` → wyczyść historię i wyłącz.
- [ ] **Reklamy i analityka Apple:** Wyłącz **Spersonalizowane reklamy** oraz wszystkie przełączniki w `Analityka i ulepszenia` (w tym *Ulepszaj Siri i dyktowanie*).
- [ ] **Ochrona skradzionego urządzenia:** Włącz w `Face ID i kod`.
- [ ] **Zaawansowana ochrona danych iCloud:** Włącz szyfrowanie end-to-end kopii zapasowych i zdjęć.
- [ ] **Tryb blokady (Lockdown Mode):** Rozważ, jeśli możesz być celem zaawansowanego spyware’u.

---

## 🛡️ 4. GrapheneOS w 2026 roku — szybki start

- [ ] **Wybór sprzętu:** Sprawdź oficjalną listę `grapheneos.org/faq#supported-devices`. Polecane pod koniec 2026: **Pixel 8/8a, Pixel 9/9a, Pixel 10/10a/10 Pro** (7 lat wsparcia, Verified Boot, Titan M2, sprzętowe MTE). Unikaj amerykańskich wersji operatorskich i sprawdź status MTE dla Pixela 11 przed zakupem.
- [ ] **Izolacja profili:** Profil główny bez usług Google; oddzielny profil (np. „Bank”) dla **Google Play w piaskownicy**, jeśli wymaga tego bank.
- [ ] **Higiena uprawnień:** Wyłączaj uprawnienie **Sieć** aplikacjom offline, odbieraj dostęp do **Czujników** i korzystaj ze **Storage Scopes** oraz **Contact Scopes**.
- [ ] **Bankowość:** Sprawdź listę społecznościową na `PrivSec.dev` i pamiętaj o przeglądarce **Vanadium** jako opcji zapasowej.

📖 *Więcej o GrapheneOS i bankach:* [GrapheneOS po polsku w 2026 roku — czy warto zainstalować i czy działają aplikacje bankowe?](https://radoslawzwolan.com/blog/blog-pl/grapheneos-po-polsku-2026-czy-warto-aplikacje-bankowe)

---

## 📚 Pełny poradnik (41 scenariuszy śledzenia + GrapheneOS od A do Z)

Ta otwarta checklista jest skróconym dodatkiem do e-booka **[„Czy Twój telefon Cię szpieguje? Jak wielkie korporacje i rządy śledzą każdy Twój ruch”](https://radoslawzwolan.com/b/PNwjB)** (EPUB bez DRM, aktualizacja listopad 2026):
- **41 udokumentowanych scenariuszy śledzenia** z realnymi przykładami i bibliografią,
- **Konfiguracja zwykłego Androida i iPhone’a** oraz **GrapheneOS od A do Z** (instalacja, Google Play w piaskownicy, polskie banki, profile, Seedvault, Passkeys),
- **Praktyczny OPSEC:** GPS offline, router domowy i DNS, VPN, Signal i SimpleX Chat, karty SIM i fałszywe stacje bazowe, czujniki oraz usuwanie metadanych EXIF.

👉 **[Zobacz polskie wydanie książki na radoslawzwolan.com](https://radoslawzwolan.com/b/PNwjB)** | **[Czytaj Blog PL](https://radoslawzwolan.com/blog/blog-pl)**
