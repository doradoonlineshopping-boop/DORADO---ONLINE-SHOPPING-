# DORADO – Android App Starter Package

ഈ ZIP-ൽ നിങ്ങളുടെ നിലവിലെ DORADO shopping website source code-ും Android app ആക്കാനുള്ള preparation documents-ും ഉൾപ്പെടുത്തിയിട്ടുണ്ട്.

## പ്രധാനമായി അറിയുക
- `website/index.html` നിങ്ങളുടെ നൽകിയ HTML ഫയലിന്റെ പകർപ്പാണ്.
- ഇത് ഇപ്പോൾ install ചെയ്യാവുന്ന Android APK/AAB അല്ല.
- നിലവിലെ HTML-ൽ Firebase configuration കണ്ടെത്തിയിട്ടില്ല. Data browser-ിലെ `localStorage`-ൽ സൂക്ഷിക്കുന്ന fallback ഉണ്ട്; അതിനാൽ വ്യത്യസ്ത customer-മാരുടെ orders/products ഒരേ shared database-ൽ സ്വയം sync ആകില്ല.
- Google Play-ൽ publish ചെയ്യുന്നതിന് മുമ്പ് HTTPS hosting, shared backend, secure admin authentication, privacy policy, app testing എന്നിവ പൂർത്തിയാക്കണം.

## ZIP-ന്റെ ഉള്ളടക്കം
- `website/index.html` – നിലവിലെ DORADO website
- `docs/PROJECT_STATUS.md` – നിലവിലെ project നിലയും ആവശ്യമായ മാറ്റങ്ങളും
- `docs/ANDROID_BUILD_STEPS_ML.md` – Android app/AAB തയ്യാറാക്കാനുള്ള ഘട്ടങ്ങൾ
- `docs/PLAY_STORE_CHECKLIST.md` – Play Console publish checklist
- `config/firebase-config.example.js` – Firebase config ചേർക്കാനുള്ള ഉദാഹരണ മാതൃക മാത്രം

## അടുത്ത ഘട്ടം
ആദ്യം Firebase project സൃഷ്ടിച്ച് Authentication, Firestore എന്നിവ ക്രമീകരിക്കണം. തുടർന്ന് website code-ൽ യഥാർത്ഥ Firebase integration, admin security, order/payment flow എന്നിവ implement ചെയ്ത് HTTPS-ൽ host ചെയ്യണം. അതിന് ശേഷമാണ് Android package/AAB build ചെയ്യേണ്ടത്.
