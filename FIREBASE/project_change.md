# Firebase me project kaise change karein (step by step)

1. Terminal open karein aur apne project directory me jayein.

2. Available Firebase projects ki list dekhein:
   ```
   firebase projects:list
   ```

3. Apne desired project ko select karne ke liye yeh command chalayein:
   ```
   firebase use --add
   ```
   - Yahan aapko list me se ek project select karna hoga.
   - Alias bhi set kar sakte hain (jaise: `default`).

4. Kisi specific project ko use karne ke liye:
   ```
   firebase use <alias>
   ```
   - `<alias>` woh naam hai jo aapne previous step me diya tha (ya `default`).

5. Ab aapka firebase CLI commands selected project par apply hongi.

**Note:**  
Aap `firebase use` command se hamesha current selected project dekh sakte hain.
