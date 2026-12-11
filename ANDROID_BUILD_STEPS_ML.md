# DORADO Android app – build steps (Malayalam)

## Stage 1 – Website/backend ready ആക്കുക
1. Firebase Console-ൽ പുതിയ project create ചെയ്യുക.
2. Firebase Authentication enable ചെയ്യുക (Email/Password അല്ലെങ്കിൽ ആവശ്യമായ sign-in method).
3. Cloud Firestore database create ചെയ്യുക.
4. Products, customers, carts, orders, settings തുടങ്ങിയ data structure തീരുമാനിക്കുക.
5. Firestore Security Rules ഉപയോഗിച്ച് customer-ന് സ്വന്തം data മാത്രം കാണാനും admins-ന് ആവശ്യമായ admin access ലഭിക്കാനും ഉറപ്പാക്കുക.
6. നിലവിലെ `index.html`-ലെ `localStorage` / Claude database ഭാഗം Firebase-ലേക്ക് മാറ്റുക. രണ്ട് admin accounts backend rules-ൽ സുരക്ഷിതമായി authorize ചെയ്യണം.
7. HTTPS hosting-ൽ website publish ചെയ്യുക.

**കുറിപ്പ്:** Firebase config example ഫയൽ ഒരു template മാത്രമാണ്. യഥാർത്ഥ Firebase project സൃഷ്ടിക്കാതെ അതിൽ പ്രവർത്തിക്കുന്ന credentials ഉണ്ടാകില്ല. Secret/service-account key ഒരിക്കലും website JavaScript-ൽ ഇടരുത്.

## Stage 2 – Android package
Website HTTPS-ൽ പ്രവർത്തിക്കുകയും mobile-ൽ ശരിയായി test ചെയ്യുകയും ചെയ്തതിന് ശേഷം:
1. PWA ആവശ്യകതകൾ (web app manifest, app icons, service worker, installability) പൂർത്തിയാക്കുക; അല്ലെങ്കിൽ Capacitor/TWA പോലുള്ള Android wrapper തിരഞ്ഞെടുക്കുക.
2. Android package name സ്ഥിരമായി തീരുമാനിക്കുക (ഉദാ. `com.dorado.shop` – ലഭ്യത പരിശോധിക്കുക).
3. App icon, splash screen, app name, navigation/back behaviour എന്നിവ ക്രമീകരിക്കുക.
4. Android-ൽ login, product browsing, cart, checkout, order history, notifications എന്നിവ test ചെയ്യുക.
5. Release signing key സുരക്ഷിതമായി സൂക്ഷിക്കുക.
6. Google Play-നായി signed Android App Bundle (`.aab`) build ചെയ്യുക.

## Stage 3 – Play Store
1. Play Console developer account തുറന്ന് identity verification പൂർത്തിയാക്കുക.
2. Store listing: app name, description, screenshots, icon, category, contact email.
3. Privacy policy URL, Data safety form, app access instructions, content rating എന്നിവ നൽകുക.
4. Google Play-യുടെ അന്നത്തെ target API, testing-track, account requirements പാലിക്കുക.
5. Internal/closed testing നടത്തി issues പരിഹരിക്കുക.
6. Production review-യ്ക്ക് submit ചെയ്യുക. Approval Google തീരുമാനിക്കുന്നതാണ്.

## ഇപ്പോൾ വേണ്ടത്
- Firebase project ID/config
- Production website URL (HTTPS)
- App package name
- App support email, privacy policy URL
- Store listing screenshots and descriptions
