# 🎓 CSS Day 1 Lab — 3 Practical Tasks

---

## ✅ Task 1: Style a Personal Header

### 🎯 Objective:
Practice using **inline**, **internal**, and **external** CSS + element/class/ID selectors + text styling.

### 🧾 Instructions:
1. Create an `index.html` page with a header that says: `"Welcome to My Website"`.
2. Apply the following styles:
   - Use **inline CSS** to change the font to `Arial`, size `32px`, and center it.
   - Use **internal CSS** (in a `<style>` tag) to give it a color `darkblue` and `text-shadow`.
   - Create an external file `style.css` and add:
     - A paragraph with class `.intro` → color: gray, font-size: 18px.
     - A paragraph with ID `#note` → color: green, bold, and aligned right.

### ✅ Skills practiced:
✅ Inline / internal / external CSS  
✅ Class & ID selectors  
✅ Font, color, text-align, and size  

---

## ✅ Task 2: Build and Style Info Cards

### 🎯 Objective:
Practice using **Box Model properties**: `padding`, `margin`, `border`, `width`, `height`, `border-radius`, and layouting.

### 🧾 Instructions:
1. Add 2–3 “cards” (divs) that contain a heading and a short paragraph.
2. Each card should have:
   - Background color
   - Border (2–4px solid with different colors)
   - Padding: at least `15px`
   - Margin between each card: `20px`
   - Different **widths** (e.g., 250px, 300px)
   - Rounded corners using `border-radius`
   - Use a `box-shadow` for visual effect

### ✨ Bonus:
Make one of the cards use a **class**, another use an **ID**, and the third styled with a simple **element selector**.

### ✅ Skills practiced:
✅ Box Model  
✅ Borders, padding, margin, width  
✅ Styling cards/layouts with variety  
✅ Class vs ID selectors

---

## ✅ Task 3: Apply Grouped Selectors and Custom Fonts

### 🎯 Objective:
Practice **grouped selectors**, multiple classes, and different **font styles & families**.

### 🧾 Instructions:
1. Add two sections: "About Me" and "Contact Info"
2. Use grouped selectors like:
   ```css
   h2, .contact-text {
     color: darkred;
     font-style: italic;
     text-align: center;
   }
   ```
3. Use custom fonts:
   - Use `Georgia` for about section
   - Use `'Courier New'` for contact section
4. In contact section, add a paragraph with class `.highlight`:
   - Background: yellow
   - Padding: 10px
   - Font-weight: bold
   - Border-left: 5px solid orange

### ✅ Skills practiced:
✅ Grouped selectors  
✅ Font-family & font-style  
✅ Class-based custom styling  
✅ Visual highlights using background + borders