# Encrypted Glyph Garden

**Aesthetic Encryption Series – Experiment 003**

This project transforms text into a living field of animated glyphs — abstract, symbolic shapes that pulse, rotate, and shimmer in response to the structure of a message. Each glyph is a visual echo of a character, a fragment of meaning rendered in motion and color.

---

## Concept

In cryptography, encryption hides meaning. In art, abstraction reveals it. This sketch borrows the *feeling* of that idea — it does not encrypt anything.

Each character in a string is simply mapped to its ASCII value, and that value drives a glyph — a symbolic, animated form whose shape, color, and behavior are derived from it. The result is a **glyph garden**: a calm or chaotic field of symbols, animated in real time. It is a reversible encoding, not a cipher.

This is not a cipher to be cracked. It’s a **visual language of secrecy** — expressive, non-literal, and deeply personal.

---

## How It Works

1. **Input**: A string of text (e.g., `"I dream in encrypted color"`)
2. **Encoding**:
   - Each character is converted to its ASCII value
   - Values are grouped and mapped to:
     - Rotation angle
     - Rotation speed
     - Shape type (circle, arc, or line)
     - Size
     - Color (via modular RGB mapping)
3. **Glyph Generation**:
   - Glyphs are arranged in an 8×8 grid
   - Each glyph is centered in its cell and animated independently
4. **Animation**:
   - Glyphs rotate continuously
   - Shapes pulse in size using sine wave modulation
   - The entire field evolves over time, revealing the rhythm of the encoded input

---

## Tools Used

- **Processing.py** – Python mode in [Processing](https://processing.org/)
- **Built-in Python functions** – For ASCII conversion and math
- **No external libraries** – Fully compatible with Processing’s native environment

---

## File Structure

├── glyph.py       # Main Processing.py sketch 

├── README.md               # Project documentation



---

## How to Run

1. Install [Processing](https://processing.org/download/)
2. Launch Processing and switch to **Python mode**
3. Open `glyph.py`
4. Run the sketch
5. Modify the `text_input` variable to visualize your own message

---

## Visual Examples

| Input Text | Visual Feel |
|------------|-------------|
| `"hello"` | Calm, symmetrical glyphs with soft rotation |
| `"chaos123"` | Jagged, fast-spinning glyphs with high contrast |
| `"I dream in encrypted color"` | Layered, poetic, slow-moving glyphs with blended hues |

Each input creates a unique visual fingerprint — a symbolic representation of the message’s structure, not its meaning.

---
## visual Output


https://github.com/user-attachments/assets/71a5d9d0-9b9f-40a1-ad6d-d74e1aab8d82


![Screenshot 2025-12-16 142027.png](Screenshot%202025-12-16%20142027.png)
---

## Why Glyphs?

A **glyph** is more than a shape — it’s a symbol of meaning. In this sketch, each glyph is:
- A **visual stand-in** for a character
- A **non-literal expression** of encoded data
- A **living symbol** that moves, pulses, and rotates with intention

This project treats encoding not as a barrier, but as a **canvas**.

---

## Related Projects

- [Encrypted Color Fields](https://github.com/MichaelJabezAnugwo/Aesthetic_Encryption_Color_Fields)  
  Visualizing text as abstract color grids via ASCII mapping

- [Visual Hash Generator (Bar Chart)](https://github.com/MichaelJabezAnugwo/Aesthetic_Hash_Bar_Chart)  
  SHA-256 hashes rendered as bar charts

---

## Author

**Michael**  
Aspiring SOC analyst & creative coder  


---

## License

MIT License — feel free to remix, expand, or build upon this work.

---

## Final Thought

> “A glyph is not a letter. It is a gesture — a mark of presence.  
> In this garden, encoding becomes expression.”
