<div align="center">

# 🐧 Linux Learning Notes: Bash Operators & Sticky Bit

### 📚 **Linux Permissions & Scripting - Asaan Bhasha Mein**

[![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.linux.org/)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jaysharma21-05)

</div>

---

## 📑 Table of Contents

- [🔒 Sticky Bit Explained](#-sticky-bit-explained)
- [🎯 Bash Operators Masterclass](#-bash-operators-masterclass)

---

<br>

# 🔒 Sticky Bit Explained

## 💡 **Sticky Bit Kya Hai? (Real-Life Analogy)**

<details open>
<summary><b>Click to expand</b></summary>

<br>

**Maano ek Public Park hai.** Us park mein koi bhi ja sakta hai, baith sakta hai aur ghum sakta hai. Lekin, wahan jo **bench (seat)** lagi hai, use sirf wahi utha kar le ja sakta hai jisne use wahan lagaya ho. Koi doosra banda kisi aur ki seat nahi chura sakta.

### 🔐 Linux mein Sticky Bit bilkul yahi kaam karta hai!

Ye ek aisi permission hai jo kisi **Shared Folder** par lagayi jati hai taaki:

- ✅ Sab log us folder mein files bana sakein
- ✅ Lekin, ek banda kisi doosre bande ki file delete **na** kar sake
- ✅ Sirf **File ka Owner** ya **Root (Superuser)** hi us file ko delete kar sakta hai

</details>

---

## 📂 **Real-World Example: /tmp Folder**

```bash
# Linux mein ek folder hota hai /tmp
# Isme system ke saare users apni temporary files rakhte hain
```

> **💭 Sochiye:** Agar Sticky Bit na hota, toh User-A, User-B ki zaroori file delete kar deta. Sticky bit ki wajah se sab apni-apni file ke maalik rehte hain.

---

## 🔍 **Sticky Bit Kaise Pehchanein?**

Jab aap `ls -l` command chalate hain, toh permissions mein **aakhir mein `t` dikhayi deta hai**.

### Example Output:

```bash
drwxrwxrwt 10 root root 4096 Jan 9 12:00 /tmp
```

> 🎯 **Yahan last mein jo `t` hai, wahi Sticky Bit hai.**

---

## ⚙️ **Sticky Bit Kaise Lagayein? (Commands)**

Sticky bit lagane ke **do raaste** hain:

### 1️⃣ **Number wala tarika (Octal)**

Normal permissions `777`, `755` hoti hain. Sticky bit ke liye hum shuru mein **1** laga dete hain.

```bash
chmod 1777 /my_shared_folder
```

### 2️⃣ **Symbol wala tarika**

Jaise hum `+x` (execute) karte hain, waise hi `+t` karte hain.

```bash
chmod +t /my_shared_folder
```

---

## 🧪 **Practical Example Script (Checking Sticky Bit)**

Aap ek aisi script bana sakte ho jo check kare ki kisi folder par Sticky Bit laga hai ya nahi:

```bash
#!/bin/bash
folder="/tmp"

# Check if Sticky Bit is set
if [ -k "$folder" ]; then
    echo "Haan! $folder par Sticky Bit laga hai. Sab safe hain! ✅"
else
    echo "Nahi, Sticky Bit nahi hai. Koi bhi kisi ki file delete kar sakta hai! ⚠️"
fi
```

> 📝 **Note:** Bash mein `-k` flag ka use Sticky Bit check karne ke liye hota hai.

---

## 📊 **Summary Table**

<div align="center">

| Feature | Bina Sticky Bit ke | Sticky Bit ke saath |
|---------|-------------------|---------------------|
| **File Banana** | ✅ Sab bana sakte hain | ✅ Sab bana sakte hain |
| **File Padhna** | ✅ Sab padh sakte hain | ✅ Sab padh sakte hain |
| **File Delete Karna** | ❌ Koi bhi kisi ki bhi file uda sakta hai | ✅ Sirf Owner hi apni file uda sakta hai |

</div>

---

<br>
<br>

# 🎯 Bash Operators Masterclass

<div align="center">

## 🐧 **Bash Ka Masterclass: Bacche Wali Bhasha Mein**

</div>

Bash scripting mein **operators** ka matlab hai **"Conditions check karna"**. Jaise hum real life mein decide karte hain, waise hi script bhi karti hai.

---

## 🔢 **1. Number Operators (Ginti ki Tulna)**

Inhe hum **"Number waale shortcuts"** kehte hain. Bash mein numbers ke liye hum `==` ki jagah ye chote codes use karte hain:

<div align="center">

| Operator | Matlab | Shortcut Analogy |
|----------|--------|------------------|
| `-eq` | Equal to | Barabar (Equal) |
| `-ne` | Not equal to | Barabar nahi hai |
| `-gt` | Greater than | Mujhse bada (Greater Than) |
| `-lt` | Less than | Mujhse chota (Less Than) |
| `-ge` | Greater or Equal | Bada ya barabar |
| `-le` | Less or Equal | Chota ya barabar |

</div>

> ⚡ **Rule:** Jab bhi **ginti (numbers)** ki baat ho, hamesha `-eq`, `-gt` waale codes lagao.

---

## 📝 **2. String Operators (Naam ya Words ki Tulna)**

Strings (yaani words/alphabet) ke liye hum asan symbols use karte hain:

- `==`: Bilkul waisa hi naam hai
  - Example: `"$name" == "JAY"`
- `!=`: Naam match nahi kar raha
- `-z`: String **"Zero"** (khali) hai. (Jaise khali tiffin box)
- `-n`: String khali **nahi** hai

---

## 📁 **3. File Test Operators (File ki Checking)**

**Sochiye aap ek detective hain aur file ki talash kar rahe hain:**

<div align="center">

| Operator | Matlab |
|----------|--------|
| `-e file` | "Oye, kya ye file **Exist** karti hai?" (Kahin bhi ho) |
| `-f file` | "Kya ye ek **File** hi hai?" (Folder toh nahi?) |
| `-d folder` | "Kya ye ek **Directory** (folder) hai?" |
| `-r file` | "Kya main ise **Read** kar sakta hoon?" |
| `-w file` | "Kya main isme **Write** (likh) sakta hoon?" |
| `-x file` | "Kya main ise **Xecute** (run) kar sakta hoon?" |

</div>

---

## 📊 **4. Example: Result Card (if-elif-else)**

Ye script batayegi ki aap pass ho ya fail:

```bash
#!/bin/bash
read -p "Apne marks batao: " mark

if [[ $mark -ge 80 ]]; then
    echo "Mubarak ho! Aap 1st Division aaye ho! 🏆"
elif [[ $mark -ge 60 ]]; then
    echo "Ache hain! Aap 2nd Division aaye ho. 👍"
elif [[ $mark -ge 40 ]]; then
    echo "Theek hai, 3rd Division pass ho gaye. 📖"
else
    echo "Dost, thodi aur mehnat chahiye. Aap Fail ho gaye ho. ❌"
fi
```

---

## 🍽️ **5. Example: Smart Menu (Case Statement)**

**Case statement ka matlab hai:** "Jaisa sawaal, waisa jawaab." Ye bilkul ek restaurant menu jaisa hai.

```bash
#!/bin/bash
echo "--- Computer Menu ---"
echo "1. Files dekhni hain (ls)"
echo "2. Kahan hoon main? (pwd)"
echo "3. Google ko check karo (ping)"
echo "4. Computer ki speed (top)"
echo "5. Aaj ki tareekh (date)"
echo "6. User badlo (Switch User)"

read -p "Ek number chuno (1-6): " choice

case "$choice" in
    1)
        ls -la
        ;;
    2)
        pwd
        ;;
    3)
        ping -c 4 google.com
        ;;
    4)
        top
        ;;
    5)
        date
        ;;
    6)
        sudo su user_name  # Username hamesha lowercase hota hai
        ;;
    *)
        echo "Bhai, sirf 1 se 6 tak hi number dabao!"
        ;;
esac
```

---

## 💡 **Pro-Tips Jo Hamesha Yaad Rakhni Hain**

<div align="center">

| Tip | Description |
|-----|-------------|
| **Spaces are Life** | `[[` aur `]]` ke dono taraf space hona chahiye. Bina space ke Bash ro padega. |
| **Quotes ka Jaadu** | Strings ko hamesha `"$variable"` (double quotes) mein rakho, taaki agar naam mein space ho toh error na aaye. |
| **Comments** | `#` laga kar likhi gayi baatein computer nahi padhta, wo sirf hamare samajhne ke liye hoti hain. |

</div>

---

<br>

<div align="center">

## 🌟 **Happy Learning!**

### Made with ❤️ for Linux Learners

---

### 📫 Connect with Me

[![GitHub](https://img.shields.io/badge/GitHub-jaysharma21--05-181717?style=for-the-badge&logo=github)](https://github.com/jaysharma21-05)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com)

---

**⭐ If you found this helpful, please star this repository!**

</div>
