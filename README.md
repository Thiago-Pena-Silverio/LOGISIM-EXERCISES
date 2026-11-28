# Digital Logic Exercises in Logisim

Digital logic circuit exercises built with Logisim — university assignments

> ⚠️ **Note:** This project was developed for academic purposes and the content (labels and signal names) is written in **Portuguese**.

---

## 🎓 Context

A collection of digital logic circuit exercises developed during the Computer Architecture / Digital Systems module, built using Logisim. The circuits range from basic logic gates to hierarchical multi-bit adders.

## 📄 Files

**[mux.circ](mux.circ):** Multiplexer circuit with inputs A and B, combining logic operations (AND, OR, XOR) and arithmetic components (Adder, Subtractor)

**[full-adder-1bit.circ](full-adder-1bit.circ):** Full 1-bit adder with inputs A, B and VEM UM (carry-in), and outputs SOMA (sum) and VAI UM (carry-out) — built from scratch using NOT, AND and OR gates

**[full-adder-3bit.circ](full-adder-3bit.circ):** 3-bit adder built hierarchically by reusing the full-adder-1bit as a sub-circuit three times in a carry chain

**[signal-level-controller.circ](signal-level-controller.circ):** Signal level control circuit with inputs x, y, z and outputs FRACO (weak), MÉDIO (medium), ALTO (high) and DESLIGADO (off)

## 🛠️ Tech Stack

- Logisim 2.7.1
- Digital logic gates (NOT, AND, OR, XOR)
- Arithmetic components (Adder, Subtractor)
- Hierarchical sub-circuit design

## 🎖️ Features

- 1-bit full adder built from logic gates 🔢

- 3-bit adder using hierarchical sub-circuits 🔗

- Multiplexer with arithmetic operations ↗

- Signal level controller with multiple outputs 💡

---

## 🖥️ How to Run

**Requirements:**

- [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution) (recommended) or [Logisim 2.7.1](http://www.cburch.com/logisim/)

**Instructions:** 💾

1. Download: Click on Code → Download ZIP
2. Extract: Unzip the file LOGISIM-EXERCISES-main.zip
3. Open Logisim
4. Go to File → Open and select the desired `.circ` file
5. The circuit will load and can be simulated immediately
