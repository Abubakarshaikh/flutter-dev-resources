Custom instructions wo settings hain jo aap Copilot ko batate hain, taake woh aapke hisaab se jawab de. Jaise aap apni coding style, language preference, ya koi specific guideline set kar sakte hain.

Real world example: Agar aap hamesha JavaScript me code chahte hain aur comments Hindi me chahiye, toh aap custom instructions me likh sakte hain: "Code JavaScript me ho aur comments Hindi me likho." Ab Copilot har baar aapke liye isi tarah ka code banayega, bina baar-baar bataye.

Custom instructions ki zarurat is liye hoti hai kyunki har developer ka apna kaam karne ka tareeqa hota hai. Agar aap har baar Copilot ko apni preferences batayenge, toh time waste hoga aur responses inconsistent ho sakte hain. Is feature ki wajah se aap ek hi dafa apni settings set kar sakte hain, aur Copilot hamesha aapke hisaab se hi jawab dega.

Example: Maan lijiye aapko har project me Python code chahiye aur comments Urdu me. Agar aap custom instructions set kar lete hain, toh Copilot har response me isi tarah ka code dega, bina aapko baar-baar batane ke.

Flutter developer example: Agar aap Flutter developer hain, toh aap custom instructions me likh sakte hain: "Code Dart me ho aur comments Urdu me likho." Isse Copilot aapke liye hamesha Dart code banayega aur comments Urdu me dalega.

Isse aapka kaam easy ho jaata hai aur har response aapke standard ke hisaab se hota hai.

Step-by-step guide for Flutter developers:

1. Visual Studio Code open karein aur Copilot extension install karein.
2. Copilot chat panel ya settings me jaayein.
3. Wahan "Custom instructions" ka option dhoondein.
4. Apni preference likhein, jaise: "Code Dart me ho aur comments Urdu me likho."
5. Save kar dein.
6. Ab jab bhi aap Copilot chat me code mangenge, woh Dart me code aur Urdu me comments dega.

Is tarah aap apne workflow ke hisaab se Copilot ko customize kar sakte hain, taake har response aapke standard ke mutabiq ho.

Note: Custom instructions mainly Copilot chat par apply hoti hain. Edit mode, agent mode, aur coding suggestions (inline, completions) me kuch settings ka asar ho sakta hai, lekin full control sirf chat mode me milta hai.

Instructions files organization:

- Instructions files Markdown format me likhe jaate hain.
- Do tarah ke instructions files hote hain:
  1. .github/copilot-instructions.md: Puri workspace par apply hota hai.
  2. *.instructions.md: Specific files ya tasks par apply hota hai, applyTo property se target kiya jaata hai.
- File ke start me YAML frontmatter hota hai, jisme applyTo property likhte hain, jaise:

---
applyTo: "**/*.py"
---

- Body me guidelines, coding standards, ya project context likhte hain.
- Multiple instructions files bana sakte hain, har ek alag language, framework, ya task ke liye.
- Workspace instructions files .github/instructions folder me store hote hain.
- User instructions files profile folder me store hote hain, aur sync ho sakte hain.
- Instructions file ka naam aap apni marzi se rakh sakte hain.

Example structure:

---
applyTo: "**/*.dart"
description: Flutter project coding guidelines
---
# Flutter Coding Standards
- Dart code likhein
- Comments Urdu me likhein
- Har function ke liye clear comments ho

Instructions file ko use karne ka tareeqa:

1. Apni workspace ya user profile me instructions file (.instructions.md) create karein.
2. File ke start me applyTo property set karein, jaise: applyTo: "**/*.dart".
3. Body me apni coding guidelines likhein.
4. Visual Studio Code me Copilot chat ya edit mode use karein.
5. Jab aap Dart file par kaam karenge, Copilot automatically instructions follow karega.

Isse aapke Dart files me hamesha aapke standards ke hisaab se code aur comments milenge.

Note: Agar instructions file me applyTo property set hai, toh Copilot automatically us file ko relevant files par apply kar deta hai. Aapko har bar manually add karne ki zarurat nahi hoti.

Agar aap chahte hain ke Copilot hamesha utils folder ke existing functions use kare aur naye function na banaye, toh yeh guideline instructions file me likhein. Jaise:
- Hamesha utils folder ke existing functions use karo
- Naye function na banao, sirf already defined functions ka istemal karo

Isse Copilot har relevant file par automatically yeh rule follow karega. Prompt file me likhne se sirf us prompt ke liye apply hota hai, instructions file me likhne se har relevant file par apply ho jata hai (agar applyTo property set hai).

Note: Aap ek se zyada instructions files bana sakte hain, chahe woh sirf Dart language ke liye ho. Har file me alag tasks, modules, ya guidelines specify kar sakte hain, jaise ek file widgets ke liye, doosri file API integration ke liye, teesri file testing standards ke liye.