# Steven's Smart Tip Calculator

A lightweight, modern web tip calculator featuring **Steven's Magic Tip Algorithm**, split-bill support, and one-click receipt copy.

🔗 **Live App**: [https://tip.tingtingz.net](https://tip.tingtingz.net)

---

## ⚡ Highlights

- **🪄 Steven's Magic Tip Algorithm**: Smart checksum-based tip calculation.
- **📊 Standard Tip Presets**: Quick options for 15%, 18%, 20%, and 25%.
- **👥 Bill Splitting**: Real-time per-person share calculation.
- **📋 One-Click Copy**: Instantly copy the bill breakdown to clipboard.
- **📱 Mobile-Optimized**: Responsive dark-mode UI with "Add to Home Screen" support.
- **🚀 Zero Dependencies**: Pure HTML5, CSS3, and JavaScript.

---

## 🧮 Steven's Algorithm

```javascript
function paymeal(pretax, tax) {
  return Math.round((1.15 * pretax + tax) * 100) / 100;
}

function steven_paymeal(pretax, tax) {
  let normal = paymeal(pretax, tax);
  let magicBase = Math.floor(normal * 10) / 10;
  let temp = Math.round(magicBase * 10);
  let totalDigits = 0;

  while (temp > 0) {
    totalDigits += (temp % 10);
    temp = Math.floor(temp / 10);
  }

  return magicBase + 0.01 * (totalDigits % 10);
}

function steven_tip(pretax, tax) {
  return Math.round((steven_paymeal(pretax, tax) - pretax - tax) * 100) / 100;
}
```

---

## 💻 Quick Start

Open `index.html` directly in any browser, or serve it locally:

```bash
python3 -m http.server 8080
```
