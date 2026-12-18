# Haimana Radio Chat — Android APK

Proiect complet Android WebView pentru **Haimana Radio Chat**, configurat cu:
- Iconiță de instalare și lansare cu sigla **Radio Haimana** (toate rezoluțiile Android + Adaptive Icon)
- Ecran de pornire (Splash Screen) cu sigla **Radio Haimana**
- Conectare automată la `http://haimanaradio.go.ro:3080/` cu failover pe `http://haimanaradio.home.ro:3080/`
- Suport complet pentru încărcare poză profil (avatar), fișiere/transferuri și mesaje vocale
- Compilare automată APK în **GitHub Actions**

## Pași pentru generare APK pe GitHub
1. Creează un repository nou pe GitHub (ex. `haimana-radio-chat-apk`).
2. Dezarhivează arhiva ZIP și urcă toate fișierele în repository (asigură-te că există și `.github/workflows/build-apk.yml`).
3. Intră în tab-ul **Actions** → **Build Haimana Radio Chat APK** → **Run workflow**.
4. După bifa verde, descarcă **HaimanaRadioChat-APK** din secțiunea **Artifacts**.
