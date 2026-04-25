# 🔁 Locator Action Automator - Chrome Extension

A lightweight Chrome extension to automate form interactions and generate data on any webpage using CSS, ID, Name, or XPath selectors.

---

## ✨ Features

- Supports **looped automation** for repeated input  
- Supports locator types: **CSS**, **ID**, **Name**, and **XPath**  
- Performs actions: **Click**, **Input**, **Random String**, **Auto-increment**, and **Select**  
- Includes **Start**, **Stop**, and **Reset** controls  
- Supports **multi-page navigation handling**  
- Provides **loop control with timing options**  
- Allows **Import/Export workflows (JSON)**  
- Keeps extension popup open during page interactions  
- Works across all standard websites  

---

## 🎨 New UI Update

Now introducing a **brand-new UI** for a smoother, cleaner, and more intuitive automation experience.  
The updated interface improves usability with better layout, clearer controls, and enhanced workflow management.

---
<img width="824" height="527" alt="Screenshot 2026-04-25 173024" src="https://github.com/user-attachments/assets/996aa346-218f-42b9-a7f9-7cd2e08b769f" />

## 🚀 Getting Started

1. **Clone or Download** this repository  
2. Open **Chrome** and go to:  
   `chrome://extensions/`  
3. Enable **Developer Mode** (top right corner)  
4. Click **"Load unpacked"**  
5. Select the extension folder  

---

## 🔧 Usage

1. Open the extension popup  
2. Add locator details:
   - **Locator Type**: css / id / name / xpath  
   - **Locator Value**: e.g., `#username`, `//input[@type='text']`  
   - **Action**: click / input / random_string / auto_increment / select  
   - **Action Value**: (Optional) Text or value to input/select  
3. Set the **loop count**  
4. Click **Start** to begin automation  
5. Use **Stop** to halt anytime  
6. Click **Reset** to clear inputs  

---

## 🛑 Limitations

- Best suited for **small forms** and **simple workflows**  
- Not a replacement for full automation frameworks like Selenium or Playwright  

---

## 🧠 Notes

- Extension popup remains open during interactions  
- Works on most form-based websites  
- Uses **localStorage** to manage stop flags and loop control  

---

## 💡 Roadmap

- Dynamic delay customization  
- Step-wise validation & execution status  
- Advanced workflow editor  
- Dark mode UI  


---

## 👨‍💻 Author

**Akash Ahmed**  
Made with 💻 and lots of automation 🚀

https://github.com/user-attachments/assets/2b589973-bf4d-4ed8-9c80-47f472633fa5



