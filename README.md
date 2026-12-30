<h1 align="center">📊 MT4 Custom Indicators — Client Modifications</h1>

<p align="center">
  <strong>Signal De-clustering · MA Trend Filter · Clean Alerts</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MQL4-FF6D00?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/MetaTrader--4-0078D7?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Freelance%20Work-6C757D?style=for-the-badge"/>
</p>

---

## 📖 Overview

Modification work on two **MetaTrader 4** signal indicator suites, delivered against written client requirements.

### 🎯 What It Does

1. 🧹 **Fixes** clustered arrows in two strategies
2. 🔕 **Gates** unwanted alerts from a sub-indicator
3. ✉️ **Standardises** notification format
4. 🎚️ **Adds** a toggle for the original strategy
5. 📉 **Adds** a permanent 200 SMA filter: signals must close on the correct side

---

## 🏗️ System Architecture

```
Price → Indicator logic → Filters (spacing, MA side) → Arrow + Alert
```

---

## ✨ Key Features

### 🔧 Suite A
| Feature | Description |
|---------|-------------|
| **Arrow spacing** | No repeated arrow clusters |
| **Arrow size** | Reduced for readability |
| **Alerts** | Configurable and consistently formatted |

### 🔧 Suite B
| Feature | Description |
|---------|-------------|
| **MA condition** | Editable type and period, default 200 SMA |
| **Candle rule** | Signal candle body fully above or below the MA |
| **Naming** | Indicator and notifications renamed |

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Language** | MQL4 |
| **Platform** | MetaTrader 4 |

---

## 📂 Project Structure

```
indicators/    # .mq4 sources (private)
```

---

## ⚠️ Disclaimer

> This is a **showcase repository**. Source code is not included.  
> Client work: names and source code are not published.

---

## 📄 License

All rights reserved.

---

<p align="center">
  <strong>Nguyễn Mạnh Dũng</strong>
  <br/>
  <a href="https://github.com/nguyendunghd69-hash">github.com/nguyendunghd69-hash</a>
</p>
