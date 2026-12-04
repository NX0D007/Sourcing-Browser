<div align="center">

<img src="icon128.png" width="88" alt="Sourcing Browser logo">

# Sourcing Browser

### One input. Every lookup tab opened for you.

A small Chrome extension that checks a French company on several sourcing sites at once,<br>
from a **SIREN / SIRET number** or a **company name**.

![Chrome](https://img.shields.io/badge/Chrome-Extension-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
![Manifest V3](https://img.shields.io/badge/Manifest-V3-1877F2?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/Vanilla-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

---

## 💡 Why

When you check a supplier, you usually open the same sites one by one and paste the same number or name each time.
Sourcing Browser does it in one click: type once, press **Enter**, and the tabs open in the background.

---

## ✨ What it opens

| You type | Tabs opened |
|---|---|
| **A SIREN or SIRET** (9 to 14 digits) | Societe.com · Google search on Infonet.fr |
| **A company name** | Societe.com · PagesJaunes · LinkedIn company search · Google search on Infonet.fr |

Other details:
- Tabs open **in the background**, so you stay on your current page.
- A **3-second lock** stops double clicks from opening everything twice.
- **Dark / light mode** follows your system theme.
- **Fully local:** nothing is stored or sent anywhere except the sites it opens.

---

## 🚀 Installation

1. **Download** this repo (`Code` → `Download ZIP`) and unzip it
2. Go to `chrome://extensions` and turn on **Developer mode**
3. Click **Load unpacked** and select the folder
4. Click the 🔍 icon, type a SIREN, SIRET or company name, and press **Enter**

---

## 🧱 Project structure

```
Sourcing-Browser/
├── manifest.json   # Chrome extension config (Manifest V3)
├── popup.html      # The small input window (+ styles)
├── popup.js        # Detects number vs name, opens the tabs
└── icon128.png     # Extension icon
```

---

## 🔗 Related project

For building targeted supplier searches by product, supplier type and location, see **[SupplyHunter](https://github.com/NX0D007/Supply-Hunter)**.

---

## 🤝 Credits

<div align="center">

Designed & developed by **[N. Lakhnech](https://www.linkedin.com/in/n-lakhnech)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-N.%20Lakhnech-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/n-lakhnech)

</div>
