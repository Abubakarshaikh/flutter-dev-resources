# Firebase CLI Commands (Roman Urdu)

Yeh file Firebase CLI (Command Line Interface) ki tamam commands ki ek mukammal list hai, jo Roman Urdu me tarjuma ki gayi hai. In commands ko aap aasani se copy-paste kar sakte hain.

## CLI Administrative Commands

`firebase help [command]`
CLI ya kisi khaas command ke baare me madad faraham karta hai.
*Example: `firebase help deploy`*

---

`firebase init [feature]`
Maujooda directory me naya Firebase project set up karta hai. Aap features jaise `hosting`, `functions`, `firestore` waghera shuru kar sakte hain.

---

`firebase login`
Aapke Google Account se CLI ko authenticate karta hai. Agar aap remote machine par hain to `--no-localhost` flag istemal karein.

---

`firebase login:ci`
CI/CD (Continuous Integration/Continuous Deployment) jaise ghair-interactive mahol me istemal ke liye authentication token generate karta hai.

---

`firebase logout`
CLI se aapka Google Account sign out karta hai.

---

`firebase open [page]`
Aapke project ke mutaliqa resources ko browser me kholta hai. Aap page ka naam de sakte hain, jaise `hosting`, `auth`, `database`.
*Example: `firebase open hosting`*

---

`firebase projects:list`
Aapke access me mojood tamam Firebase projects ki list unke Project ID aur display name ke sath dikhata hai.

---

`firebase use [alias_or_project_id]`
CLI ke liye active Firebase project set karta hai. Aap alias (jaise `production` ya `staging`) ya સીધા Project ID istemal kar sakte hain.
*`--add` naya alias banane ke liye.*
*`--clear` active project ko hatane ke liye.*

## Project Management Commands

`firebase projects:addfirebase [project_id]`
Maujooda Google Cloud project me Firebase resources shamil karta hai.

---

`firebase projects:create [project_id]`
Naya Google Cloud project banata hai aur usme Firebase resources shamil karta hai. Aap display name bhi set kar sakte hain.

---

`firebase apps:create [platform] [display_name]`
Active project me nayi Firebase App (ios, android, ya web) banata hai.

---

`firebase apps:list [platform]`
Active project me register shuda Firebase Apps ki list unke App ID ke sath dikhata hai.

---

`firebase apps:sdkconfig [platform] [app_id]`
Firebase App ki Google services configuration (jaise `google-services.json` ya `firebase-config.js`) print karta hai.

---

`firebase apps:android:sha:create [app_id] [sha_hash]`
Di gayi Firebase Android App me naya SHA certificate hash shamil karta hai. Yeh Google Sign-In aur Phone Auth ke liye zaroori hai.

---

`firebase apps:android:sha:delete [app_id] [sha_id]`
Di gayi Firebase Android App se SHA certificate hash uski ID ke zariye delete karta hai.

---

`firebase apps:android:sha:list [app_id]`
Di gayi Firebase Android App ke liye tamam SHA certificate hashes ki list dikhata hai.

## Deployment and Local Development

`firebase deploy`
Aapke project directory se code aur assets ko active project me deploy karta hai.
*`--only [feature]` sirf makhsoos feature deploy karne ke liye (jaise `hosting`, `functions:myFunction`).*
*`-m "Deployment message"` deployment ke sath message jorne ke liye.*

---

`firebase serve`
Aapke Firebase project ko local server par chala kar test karne ki sahulat deta hai.
*`--only [feature]` sirf makhsoos feature serve karne ke liye.*
*`--host 0.0.0.0` network ke dusre devices se access karne ke liye.*

## App Distribution Commands

`firebase appdistribution:distribute [path_to_apk_or_ipa]`
App ka build (APK ya IPA) testers ke liye distribute karta hai.
*`--app [app_id]` makhsoos app ke liye.*
*`--release-notes "Bug fixes"` release notes shamil karne ke liye.*
*`--testers "user1@example.com,user2@example.com"` testers ko notify karne ke liye.*

---

`firebase appdistribution:testers:add [emails]`
Project me naye testers unke email ke zariye shamil karta hai.
*`--file /path/to/testers.txt` file se emails import karne ke liye.*

---

`firebase appdistribution:testers:remove [emails]`
Project se testers ko unke email ke zariye remove karta hai.

## Authentication (User Management) Commands

`firebase auth:export [filename]`
Active project ke tamam user accounts ko JSON ya CSV file me export karta hai.
*`--format [json|csv]` file format batane ke liye.*

---

`firebase auth:import [filename]`
JSON ya CSV file se user accounts ko active project me import karta hai. Yeh command passwords ko update nahi karta.

## Cloud Firestore Commands

`firebase firestore:delete [path]`
Active project ke database se documents ya collections delete karta hai.
*`--recursive` poori collection aur uske sub-collections ko delete karne ke liye.*

---

`firebase firestore:indexes`
Aapke project ke database ke liye composite indexes JSON format me list karta hai.

## Cloud Functions for Firebase Commands

`firebase functions:config:clone`
Ek project se dusre project me environment configuration clone karta hai.

---

`firebase functions:config:get`
Active project ke Cloud Functions ke maujooda environment configuration values hasil karta hai.

---

`firebase functions:config:set some.key="value"`
Active project ke Cloud Functions ke liye environment configuration values set karta hai.

---

`firebase functions:config:unset [keys]`
Active project ke runtime configuration se values hatata hai.

---

`firebase functions:log`
Deploy shuda Cloud Functions ke logs dikhata hai.
*`--only [function_name]` sirf makhsoos function ke logs dekhne ke liye.*

---

`firebase functions:delete [function_names]`
Pehle se deploy shuda ek ya ek se zyada functions ko delete karta hai.
*`--force` confirmation prompt ko bypass karne ke liye.*

## Hosting Commands

`firebase hosting:disable`
Active Firebase project ke liye Firebase Hosting traffic rok deta hai aur "Site Not Found" page dikhata hai.

---

`firebase hosting:sites:create [site_id]`
Active Firebase project me ek nayi Hosting site banata hai.

---

`firebase hosting:channel:deploy [channel_id]`
Aapke Hosting content aur config ko diye gaye preview channel par deploy karta hai. Yeh testing ke liye mufeed hai.

---

`firebase hosting:clone [source_site_and_channel] [target_channel]`
Ek channel (source) se version ko dusre channel (target) par clone karta hai.
*Example: `firebase hosting:clone my-app:live my-app:staging`*

## Realtime Database Commands

`firebase database:get [path]`
Active project ke database se di gayi path ka data hasil karta hai aur use JSON ke taur par dikhata hai.

---

`firebase database:push [path]`
Di gayi path par list me naya data push karta hai. Har push ek unique ID generate karta hai.

---

`firebase database:remove [path]`
Di gayi path par tamam data delete karta hai.

---

`firebase database:set [path]`
Di gayi path par maujooda data ko naye data se replace karta hai.

---

`firebase database:update [path]`
Di gayi path par data ko qisman update karta hai, baghair dusre data ko delete kiye.

## FlutterFire Commands

`flutterfire configure`
Aapke Flutter project ko Firebase ke sath configure karta hai. Yeh command `lib/firebase_options.dart` file generate karti hai jo aapke project ko Android, iOS, aur Web ke liye Firebase se jorti hai.
*`--project=[project_id]` makhsoos Firebase project ke liye configure karne ke liye.*

flutterfire configure --project=varietyrealm-development