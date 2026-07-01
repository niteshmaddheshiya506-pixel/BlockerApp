# SafeGuard - Adult Content Blocker (Android)

Ek real Android Studio project hai, chat ke andar demo nahi hoga - neeche diye
steps follow karke aap ise apne PC par build karke apne phone par install kar
sakte hain.

## Build karne ke steps

1. **Android Studio install karein** (agar nahi hai): https://developer.android.com/studio
2. Is `PornBlocker` folder ko **"Open an existing project"** se Android Studio me kholein.
3. Gradle sync hone dein (pehli baar internet chahiye, dependencies download hoti hain).
4. `app/src/main/java/.../activities/LoginActivity.kt` me `WEB_CLIENT_ID` ki jagah apna
   Google OAuth Web Client ID daalein (neeche step 5 dekhein).
5. Build > Make Project, phir Run ▶️ button se apne phone/emulator par install karein.

## Google Sign-In setup (zaroori)

1. https://console.firebase.google.com par jaake naya project banayein.
2. Project me Android app add karein, package name: `com.blocker.safeguard`
3. `google-services.json` download karke `app/` folder me daalein.
4. `build.gradle` (project) aur `app/build.gradle` me comment kiye hue
   `google-services` lines uncomment kar dein.
5. Firebase Console > Authentication > Sign-in method > Google > Enable karein.
   Wahan se aapko "Web client ID" milega — usse `LoginActivity.kt` me paste karein.

**Agar Google Sign-In abhi skip karna hai** to bhi app fully chalega — bas
`LoginActivity` me temporarily simple email/PIN based registration use kar
sakte hain, baaki 9 features waise hi kaam karenge.

## Blocking kaise kaam karta hai

- `BlockerAccessibilityService` Chrome ki address bar padhta hai (Accessibility
  permission ke through) aur `BlockList.kt` me diye keywords + custom
  domains se match karta hai.
- Match hone par turant `BlockOverlayActivity` (red block screen) dikhta hai
  aur Chrome ko background me bhej diya jata hai.
- Apni khud ki domain list add karni ho to `app/src/main/assets/blocklist.txt`
  me ek line me ek domain likhein. Public updated list ke liye
  https://github.com/StevenBlack/hosts jaisa resource use kar sakte hain.

## Zaroori limitations (honestly batana zaroori hai)

1. **Prevent Uninstall 100% guarantee nahi de sakta** — Android ka Device Admin
   API se uninstall block hota hai jab tak admin active hai, lekin user
   technically Settings > Security > Device Admin Apps me jaakar admin
   deactivate karke phir uninstall kar sakta hai. Isko aur mushkil banane ke
   liye Settings app tak access limit karna Android policy ke against hai —
   koi bhi legal app 100% uninstall-proof nahi ho sakta.
2. **Google Play Store policy** — agar aap ye app Play Store par publish
   karna chahte hain, to "force uninstall prevention" wale apps reject ho
   sakte hain policy violation ke wajah se. Zyadatar aise blocker apps
   direct APK (sideload) se distribute hote hain, jaise BlockerX, Covenant
   Eyes karte hain.
3. **Chrome updates** — Chrome kabhi kabhi apne internal view IDs badalta
   hai, jisse URL bar read karna thoda break ho sakta hai. `BlockerAccessibilityService`
   me fallback text-matching already diya hai, phir bhi occasionally
   `url_bar` id ko update karna pad sakta hai naye Chrome version ke saath.
4. Agar user Chrome ke alawa doosra browser install kar le (Firefox, Brave,
   etc), to unhe block karne ke liye Manifest me un browsers ke package
   names bhi Accessibility service me add karne honge — abhi sirf Chrome
   configured hai.

## App structure

```
app/src/main/java/com/blocker/safeguard/
  activities/   -> Saare screens (Login, SetupPassword, Lock, Permission, Home, Settings, ChangePassword, BlockOverlay)
  services/     -> BlockerAccessibilityService (core blocking engine)
  receivers/    -> MyDeviceAdminReceiver (uninstall protection), BootReceiver
  utils/        -> PrefsManager (encrypted storage), BlockList (detection logic)
```
