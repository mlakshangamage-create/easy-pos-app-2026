# Easy POS - Android APK build

මෙය ඔබ ලබාදුන් Easy POS HTML ගොනුව Android WebView යෙදුමක් ලෙස සකස් කර GitHub Actions මගින් APK එකක් සාදාගැනීමට සකස් කළ ව්‍යාපෘතියකි.

## GitHub භාවිතය
1. මෙම ZIP එක extract කරන්න.
2. ඇතුළත ඇති සියලුම ගොනු සහ `.github` folder එක GitHub repository එකේ root එකට upload කරන්න.
3. GitHub හි Actions tab එකට ගොස් "Build Easy POS APK" workflow එක තෝරන්න.
4. "Run workflow" ඔබන්න.
5. Build එක සාර්ථක වූ පසු workflow run එකේ Artifacts යටතේ `easy-pos-debug-apk` බාගන්න.
6. ZIP එක extract කර `app-debug.apk` Android දුරකථනයට ගෙන install කරන්න.

## සටහන
- මෙය පරීක්ෂණ/පුද්ගලික භාවිතය සඳහා debug APK එකකි; Play Store release signing නොමැත.
- යෙදුමේ දත්ත මෙම Android app එකේ WebView local storage තුළ තබාගනී. App data clear කිරීම හෝ app uninstall කිරීමෙන් දත්ත මැකිය හැකි බැවින් Settings තුළ ඇති Backup/Restore භාවිතා කරන්න.
- Tailwind CSS සහ Google Fonts මුල් HTML එකේ CDN මගින් load වන නිසා ඒවා ලබාගැනීමට අන්තර්ජාලය අවශ්‍ය විය හැක.
