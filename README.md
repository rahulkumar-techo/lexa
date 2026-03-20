

# 🚀 Lexa UI/UX Design System

> A modern, responsive, AI-first mobile design system built for the Lexa language learning platform.

---

# 🎯 Overview

Lexa UI is a **mobile-first, fluid, dark-themed design system** optimized for:

* 📱 All mobile screen sizes (320px → tablets)
* ⚡ Performance + smooth UX
* 🧠 AI-driven interaction (voice + chat)
* 🎨 Premium, futuristic visual identity

---

# 🎨 Color System

## 🔹 Base Colors

| Token    | Value   | Usage             |
| -------- | ------- | ----------------- |
| `--deep` | #0A0812 | Main background   |
| `--p2`   | #1A1628 | Cards / surfaces  |
| `--p3`   | #221E34 | Elevated surfaces |

## 🔹 Accent Colors

| Token     | Value   | Usage              |
| --------- | ------- | ------------------ |
| `--vio`   | #6B3FA0 | Primary accent     |
| `--vio2`  | #9B6DD1 | Gradient highlight |
| `--teal`  | #1ABCA8 | AI / interaction   |
| `--teal2` | #4DDBC9 | Glow / hover       |

## 🔹 Semantic Colors

| Type  | Color   |
| ----- | ------- |
| Gold  | #C9A84C |
| Coral | #E8735A |

## 🔹 Text Colors

| Type      | Value                  |
| --------- | ---------------------- |
| Primary   | #E8E3FF                |
| Secondary | rgba(232,227,255,0.5)  |
| Hint      | rgba(232,227,255,0.28) |

---

# 🔤 Typography System

## Font Family

```
DM Sans, system-ui, sans-serif
```

## Type Scale (Fluid)

| Token     | Size        |
| --------- | ----------- |
| `--t-xs`  | 9px → 10px  |
| `--t-sm`  | 11px → 12px |
| `--t-bas` | 12px → 14px |
| `--t-md`  | 13px → 15px |
| `--t-lg`  | 17px → 20px |
| `--t-xl`  | 21px → 26px |

## Headings

| Class | Size | Weight |
| ----- | ---- | ------ |
| `.h1` | XL   | 800    |
| `.h2` | LG   | 700    |
| `.h3` | MD   | 700    |

---

# 📏 Spacing System

| Token  | Value   |
| ------ | ------- |
| `--s1` | 4–6px   |
| `--s2` | 8–12px  |
| `--s3` | 12–18px |
| `--s4` | 16–24px |

👉 Based on **8pt grid system**

---

# 🧱 Layout System

## 📱 Breakpoints

| Device  | Range         |
| ------- | ------------- |
| Mobile  | ≤520px        |
| Tablet  | 521px – 860px |
| Desktop | ≥861px        |

## 📐 Container

* Max width: **390px**
* Full height: `100vh / dynamic`
* Mobile: Fullscreen (no border radius)

---

# 🔘 Buttons

## 🔥 Primary Button (`.btn-p`)

| Property   | Value                    |
| ---------- | ------------------------ |
| Height     | ~44–52px                 |
| Padding    | `--bp` (11–14px)         |
| Radius     | `--r` (~12px)            |
| Background | Gradient (violet → teal) |
| Text Color | White                    |
| Font       | 600                      |

### Effects:

* Hover: Glow
* Active: Scale (0.97)

---

## ⚪ Secondary Button (`.btn-s`)

| Property   | Value       |
| ---------- | ----------- |
| Background | Transparent |
| Border     | 0.5px       |
| Color      | Muted text  |

---

## 🔗 Ghost Button (`.btn-g`)

* Minimal text button
* Used for links (Sign In / Skip)

---

# 🧩 Components

## 🧊 Card

```
background: rgba(26,22,40,0.85)
border: 0.5px solid
backdrop-blur: 20px
```

---

## ✍️ Input Field

| Property   | Value         |
| ---------- | ------------- |
| Height     | ~44px         |
| Radius     | 8–11px        |
| Background | `--p2`        |
| Focus      | violet border |

---

## 🟣 Avatar

* Gradient: violet → teal
* Circular
* Optional camera overlay

---

## 📊 Progress Bar

| Height | 4px |
| Fill | Gradient |
| Radius | 2px |

---

## 🎭 Scenario Card

* Height: ~60–80px
* Layout: icon + text + badge
* Hover: background elevation

---

# 🎙️ Signature Component

## 🔥 Voice Orb

| Property   | Value          |
| ---------- | -------------- |
| Size       | 50px → 64px    |
| Shape      | Circle         |
| Background | Gradient       |
| Animation  | Pulse + ripple |

👉 This is **Lexa’s core identity**

---

# 📱 Navigation

## Bottom Navigation

| Height | 52px → 68px |
| Items | 4 |
| Layout | Flex evenly |

Tabs:

* Home
* Scenarios
* Progress
* Profile

---

# 🎬 Animations

| Type         | Duration |
| ------------ | -------- |
| Fade + Slide | 300ms    |
| Button press | 150ms    |
| Orb pulse    | infinite |
| Typing dots  | loop     |

---

# 🧠 UX Principles

## ✅ Do

* One primary action per screen
* Use spacing generously
* Keep text minimal
* Focus on conversation flow

## ❌ Avoid

* Cluttered UI
* Too many buttons
* Heavy paragraphs

---

# ⚡ Responsiveness Rules

* Use `clamp()` for all sizes
* Avoid fixed px
* Use flex layouts
* Ensure touch targets ≥ 44px
* Always support:

  * Small phones (320px)
  * Large phones
  * Tablets

---

# 🧪 Accessibility

* Minimum text size: 12px
* Contrast ratio: High (dark mode optimized)
* Buttons ≥ 44px height

---

# 🛠 Tech Stack Mapping

| Layer      | Tech                    |
| ---------- | ----------------------- |
| UI         | HTML / CSS / NativeWind |
| Mobile     | Expo (React Native)     |
| Animations | Reanimated / CSS        |
| Icons      | SVG / Lucide            |

---

# 🚀 Design Philosophy

> Lexa is not just an app — it is an **AI companion for language learning**

* Calm
* Intelligent
* Minimal
* Futuristic

---

# 📌 Notes

* Fully responsive (fluid design system)
* Optimized for mobile-first UX
* Designed for scalability (multi-language support)

---

# ✨ Future Improvements

* Dynamic theming
* Voice waveform visualization
* AI adaptive UI
* Personalization engine

---

# 🧠 Final Thought

> "Make it feel like you're talking to a human, not using an app."

https://claude.ai/public/artifacts/e4944453-1674-4891-b029-e8216ac41df6