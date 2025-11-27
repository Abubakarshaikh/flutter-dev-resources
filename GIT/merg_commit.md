# development branch ko main me merge karne ki command

1. Pehle main branch par checkout karein:
   ```
   git checkout main
   ```

2. Ab development branch ko main me merge karein:
   ```
   git merge development
   ```

3. Agar merge ke dauraan conflict aaye aur aap merge ko cancel karna chahein, toh yeh command chalayein:
   ```
   git merge --abort
   ```

   Isse aapka code wapas us state me aa jayega jo merge se pehle thi (last main branch commit).

---

## Sirf development branch ke last commit ko main me merge karne ki command

1. Pehle main branch par checkout karein:
   ```
   git checkout main
   ```

2. Ab development branch ke last commit ka hash hasil karein:
   ```
   git log development -1
   ```
   (Yahan se commit hash copy karein, jaise: `abc1234`)

3. Us commit ko main branch me merge karein:
   ```
   git cherry-pick <commit-hash>
   ```
   (Yahan `<commit-hash>` ki jagah apna copied hash paste karein.)

   Isse sirf development branch ka last commit main branch me add ho jayega.

**Note:**  
Agar cherry-pick karte waqt yeh message aaye:
```
The previous cherry-pick is now empty, possibly due to conflict resolution.
nothing to commit, working tree clean
```
Toh iska matlab hai ki ya toh woh commit ki changes pehle se hi main branch me hain, ya conflict resolve karte waqt koi nayi change nahi bachi.  
Aise case me cherry-pick ko skip karne ke liye yeh command chalayein:
```
git cherry-pick --skip
```
