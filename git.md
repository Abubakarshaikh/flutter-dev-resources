# Git Commands Guide (Roman Urdu)

## Chapter 1: Branches ka Difference Dekhna

### Problem

Dono branches (main aur development) me difference dekhna hai, aur yeh samajhna hai ke agar last commit merge karen to kaunsi file ayegi.

### Solution

1. Branches ka difference dekhne ke liye:
```
git diff main development
```

2. Sirf file list dekhne ke liye jo different hain:
```
git diff --name-only main development
```

3. Agar last commit merge karte hain (development se main me), to woh files ayengi jo development branch me latest hain. Yani, merge ke baad wohi files main branch me reflect hongi jo development branch me hain.

---

## Chapter 2: Development Branch ke Changes Main Branch me Merge Karna

### Problem

Development branch ke changes main branch me merge karne hain.

### Solution

1. Changes commit karo:
```
git add .
git commit -m "message"
```
2. Main branch par jao:
```
git checkout main
```
3. Merge karo:
```
git merge development
```
4. Remote par push karo (agar zarurat ho):
```
git push origin main
```

---

## Chapter 3: Sirf Selected Commit ya Changes Merge Karna

### Problem

Kya hum sirf selected commit ya changes merge kar sakte hain (poora branch nahi)?

### Solution

Haan, aap specific commit ko cherry-pick kar ke merge kar sakte hain:

1. Pehle main branch par jao:
```
git checkout main
```
2. Us commit ka hash copy karo jo development branch me hai (e.g. `abc123`):
```
git log development
```
3. Ab us commit ko main branch me merge karo:
```
git cherry-pick abc123
```

Is tarah sirf selected commit main branch me add ho jayega, poora branch merge nahi hoga.

---

## Chapter 4: Sirf Specific File(s) Ko Commit Karna (Hot Commit)

### Problem

Agar aapko sirf ek ya kuch specific files ko commit karna hai (sabhi files nahi).

### Solution

1. Sirf specific file ko stage karo:
```
git add filename.txt
```
Ya multiple files:
```
git add file1.txt file2.txt
```

2. Ab commit karo:
```
git commit -m "message"
```

Is tarah sirf selected files ka commit banega, baaki files staging me nahi aayengi.

---

## Chapter 5: "fatal: pathspec ... did not match any files" Error

### Problem

`git add filename` karte waqt error aata hai:
```
fatal: pathspec 'add_cook_chill_reheat.dart' did not match any files
```
Jabke file maujood hai.

### Solution

Is error ke possible reasons aur solutions:

1. **Galat directory me hain:**  
   Check karein ke aap usi folder me hain jahan file hai.  
   ```
   ls
   ```
   se files ki list dekhein.

2. **File ka naam galat likha hai:**  
   File ka exact naam (case-sensitive) check karein.  
   ```
   ls | grep add_cook_chill_reheat
   ```

3. **File abhi tak create/save nahi hui:**  
   Agar file editor me hai, ensure karein ke file save ho chuki hai.

4. **File .gitignore me to nahi?**  
   Agar file `.gitignore` me listed hai to git usay ignore karega.

5. **Untracked/unstaged changes:**  
   ```
   git status
   ```
   se dekhein file list me aa rahi hai ya nahi.

**Summary:**  
- Sahi directory me ho, file ka naam sahi ho, file save ho, aur `.gitignore` me na ho.
- `git status` se file ki presence check karo.