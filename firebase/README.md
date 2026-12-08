# Ochrona przed botami: co ustawić (krok po kroku)

Kod w tej gałęzi działa od razu po scaleniu, ale niektóre zabezpieczenia trzeba włączyć w panelach.
**Ważna kolejność: najpierw krok 1 (konto admina), potem scalenie PR, potem krok 2 (reguły).**

> Jeśli strona będzie też pod Twoją domeną (np. `quote.floem.co.uk`), wpisuj ją **obok** `sztuciedz.github.io` wszędzie tam, gdzie poniżej pada domena, oraz dodaj ją w Firebase → Authentication → Settings → *Authorized domains*.

## 1. Konto admina w Firebase (przed scaleniem PR)
1. https://console.firebase.google.com → projekt *quoteroom-d3cde* → **Authentication** → *Get started* → **Email/Password** → włącz → Save.
2. Zakładka **Users** → *Add user* → wpisz swój e-mail i NOWE, silne hasło (nie `admin123`, ono jest dziś publicznie widoczne).
3. Skopiuj **User UID** nowego użytkownika.
4. **Firestore Database** → *Start collection* → nazwa `admins` → Document ID = wklejony UID → dodaj pole `email` (string) z Twoim e-mailem → Save.

## 2. Reguły bazy i plików (zaraz po scaleniu PR)
1. **Firestore Database → Rules** → wklej całą zawartość `firebase/firestore.rules` → **Publish**.
2. **Storage → Rules** → wklej `firebase/storage.rules` → **Publish** (jeśli Firebase zapyta o uprawnienie do sprawdzania Firestore, kliknij *Grant*).
3. Zaloguj się do panelu admina nowym kontem. Stare hasło zostanie automatycznie usunięte z publicznych danych.

## 3. Niewidzialna reCAPTCHA v3 dla Firebase (App Check)
1. https://www.google.com/recaptcha/admin/create → typ **reCAPTCHA v3** (score based) → domena `sztuciedz.github.io` → Submit.
2. Skopiuj **site key** (klucz witryny) i podeślij go Claude'owi (albo wklej w `index.html` w `RECAPTCHA_V3_SITE_KEY`).
3. Firebase → **App Check** → *Apps* → Twoja aplikacja web → **reCAPTCHA** → wklej **secret key** → Save.
4. Odczekaj 1–2 dni i sprawdź w App Check → *APIs* → Firestore, że prawie wszystkie żądania są „Verified”. Dopiero wtedy kliknij **Enforce** (dla Firestore i Storage). Wcześniej nic nie jest blokowane.

## 4. Szybki test „czy jesteś człowiekiem” na wejściu (Cloudflare Turnstile)
1. https://dash.cloudflare.com → załóż darmowe konto → **Turnstile** → *Add widget* → domena `sztuciedz.github.io` → tryb **Managed**.
2. Skopiuj **site key** i podeślij Claude'owi (albo wklej w `TURNSTILE_SITE_KEY`). Pusty klucz = test wyłączony.

## 5. „Jestem człowiekiem” przy wysyłaniu wyceny (Web3Forms)
1. https://app.web3forms.com → Twój formularz → ustawienia **Spam protection / Block spam** → wybierz **hCaptcha** → Save.
   (Pole jest już na stronie; po włączeniu Web3Forms odrzuca wiadomości bez zaznaczonego pola.)
