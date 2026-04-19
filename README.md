# 🎯 masdrick.cfg — CS2 Config

> Personal CS2 config by **MasDr1ck** · Sensitivity · Crosshair · Binds · HUD

---

## ⚙️ Основные настройки

| Параметр | Значение |
|---|---|
| 🖥️ Разрешение | `1440 × 1080` |
| 🖱️ Чувствительность | `0.5` |
| 👁️ Viewmodel FOV | `68` |
| 🎯 Crosshair Style | `4 (Static)` |
| 💰 Buy budget (high) | `5000` |
| 📡 Rate | `786432` |

---

## 🔬 Прицел

```
Style:      4 (Static)
Size:       1.5
Thickness:  0.1
Gap:        -3
Alpha:      255
Color:      4 (Cyan)
Dot:        Off
T-shape:    Off
```

---

## 🔑 Биндинги

| Клавиша | Действие |
|---|---|
| `Mouse5` | JumpThrow |
| `Mouse4` | Push-to-talk |
| `Mouse3` | Ping |
| `Shift` | Duck (пригнуться) |
| `Ctrl` | Sprint |
| `MWheelDown` / `Space` | Jump |
| `C` | Smoke (slot8) |
| `X` | Flashbang (slot7) |
| `Z` | Molotov (slot10) |
| `F` | Inspect weapon |
| `B` | Buy menu |
| `T` | Spray menu |
| `Capslock` | `say ns :)` |
| `1` / `2` / `4` | Weapon → right hand |
| `3` | Weapon → left hand |

---

## 📁 Установка

**1.** Скопируй файл `masdrick.cfg` в папку:

```
C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\game\core\cfg
```

**2.** Запусти игру и активируй конфиг через консоль:

```
exec masdrick
```

---

## 🪄 JumpThrow

Бинд на `Mouse5` для броска гранаты с прыжком:

```
alias "+boing" "+jump"
alias "+ding" "-attack; -attack2"
alias "+dong" "-jump"
bind "mouse5" "+boing; +ding; +dong"
```

---

<div align="center">
  <sub>Made by MasDr1ck · CS2 · 1440×1080</sub>
</div>
