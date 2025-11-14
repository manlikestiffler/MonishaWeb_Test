Optimized AI Prompt: Fully Responsive Monisha Inventory Website
I want you to generate a **fully responsive Monisha Inventory web app** layout using **React and Tailwind CSS**. 
The website should work perfectly on **mobile, tablet, and desktop devices**, with a layout that **automatically adjusts** for any screen size. 
Please follow these detailed instructions and include examples for different devices.

---

### **1️⃣ Tailwind Setup**
- Assume Tailwind CSS is installed and working in a React project.
- Use responsive prefixes (`sm:`, `md:`, `lg:`, `xl:`) for all styles.
- Use `container mx-auto px-4` to center content and add padding.

---

### **2️⃣ Header / Navbar**
- Should include:
  - Website title: **Monisha Inventory**
  - Navigation links: Dashboard, Products, Orders
- Responsive behavior:
  - **Mobile (≤ 640px):** stacked vertically, small font (`text-xl`), links with spacing (`gap-2`)
  - **Tablet (≥ 768px):** links horizontal (`sm:flex-row`), medium font (`text-2xl`)
  - **Desktop (≥ 1024px):** links horizontal, large font (`text-3xl`)
- Example:
  ```jsx
  <header className="flex flex-col sm:flex-row items-center justify-between py-4 bg-blue-600 text-white px-4">
    <h1 className="text-xl sm:text-2xl lg:text-3xl font-bold">Monisha Inventory</h1>
    <nav className="flex flex-col sm:flex-row gap-2 sm:gap-6 mt-2 sm:mt-0">
      <a href="#">Dashboard</a>
      <a href="#">Products</a>
      <a href="#">Orders</a>
    </nav>
  </header>

3️⃣ Sidebar Navigation

Mobile: full-width above main content (w-full), links stacked

Desktop: fixed width (w-64), vertical links

Example:

<aside className="w-full lg:w-64 bg-gray-100 p-4">
  <ul className="flex lg:flex-col gap-2">
    <li><a href="#">Dashboard</a></li>
    <li><a href="#">Products</a></li>
    <li><a href="#">Orders</a></li>
  </ul>
</aside>

4️⃣ Dashboard Cards

Metrics like Total Products, Total Orders

Grid layout:

Mobile: 1 column

Tablet: 2 columns (sm:grid-cols-2)

Desktop: 4 columns (lg:grid-cols-4)

Each card: white background, shadow, rounded corners

Example:

<div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
  <div className="bg-white p-4 rounded shadow">
    <h2 className="text-lg font-bold">Total Products</h2>
    <p className="text-2xl mt-2">120</p>
  </div>
  <div className="bg-white p-4 rounded shadow">
    <h2 className="text-lg font-bold">Total Orders</h2>
    <p className="text-2xl mt-2">80</p>
  </div>
  <!-- Add more cards -->
</div>

5️⃣ Forms (Add/Edit Product)

Responsive grid:

Mobile: 1 column (grid-cols-1)

Tablet/Desktop: 2 columns (md:grid-cols-2)

Buttons:

Mobile: full-width

Desktop: auto-width

Example:

<form className="grid grid-cols-1 md:grid-cols-2 gap-4">
  <div>
    <label className="block mb-1">Product Name</label>
    <input className="w-full border rounded px-2 py-1" type="text" />
  </div>
  <div>
    <label className="block mb-1">Quantity</label>
    <input className="w-full border rounded px-2 py-1" type="number" />
  </div>
  <div className="md:col-span-2">
    <button className="bg-blue-600 text-white px-4 py-2 rounded mt-2 w-full md:w-auto">
      Save
    </button>
  </div>
</form>

6️⃣ Inventory Table

Scrollable horizontally on mobile (overflow-x-auto)

Columns: Item, Quantity, Price, Actions

Example:

<div className="overflow-x-auto">
  <table className="min-w-full border">
    <thead className="bg-gray-100">
      <tr>
        <th className="p-2 text-left">Item</th>
        <th className="p-2 text-left">Quantity</th>
        <th className="p-2 text-left">Price</th>
        <th className="p-2 text-left">Actions</th>
      </tr>
    </thead>
    <tbody>
      <tr className="border-t">
        <td className="p-2">Trousers</td>
        <td className="p-2">50</td>
        <td className="p-2">$10</td>
        <td className="p-2 flex gap-2">
          <button className="bg-green-600 text-white px-2 py-1 rounded">Edit</button>
          <button className="bg-red-600 text-white px-2 py-1 rounded">Delete</button>
        </td>
      </tr>
    </tbody>
  </table>
</div>

7️⃣ Typography & Spacing

Use responsive font sizes for headings and text (text-sm sm:text-base md:text-lg lg:text-xl)

Use Tailwind spacing (p-, m-, gap-) for clean layout

8️⃣ Overall Layout

Use flexbox and grid for auto layouts.

Avoid fixed widths, prefer percentages, flex, grid.

Ensure all components adapt to mobile, tablet, and desktop.

9️⃣ Testing Examples

Mobile: 375px width → all cards stacked, sidebar full width, table scrollable

Tablet: 768px width → 2-card columns, sidebar above content, forms 2 columns

Desktop: 1024px width → 4-card columns, sidebar fixed left, forms 2 columns, buttons auto-width

10️⃣ Output Requirements

Provide full React JSX code ready to copy-paste.

Include header, sidebar, dashboard cards, form, and inventory table.

Apply responsive Tailwind classes with comments explaining responsiveness.

Include dummy data so it is immediately testable.

Make the website production-ready for real users on all devices.

Extra Instruction:
Make the design modern, clean, and Figma-style, with subtle shadows, rounded corners, and spacing that looks professional on every devic