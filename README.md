# 📝 React Todo List

<div align="center">
  <img src="./public/Todo_full.svg" alt="Todo App Logo" width="150"/>
  <h3>A modern, sleek, and responsive Todo List application built with React, Vite, and Bun.</h3>
</div>

---

## 🌐 Live Demo

**[👉 View Live Project Here](https://react-todo-list-by-jaypatel.vercel.app/)**

---

## 🚀 Features

- **Add & Manage Tasks**: Easily add new tasks to your list.
- **Task Completion**: Mark tasks as completed with a single click.
- **Delete & Clear**: Remove individual tasks or clear the entire list at once.
- **Local Storage Persistence**: Your tasks are saved directly in your browser's `localStorage` and will remain even after refreshing the page.
- **Live Date & Time**: Keeps you updated with real-time date and time display.
- **Responsive UI**: A clean, modern interface that works perfectly across all devices.

---

## 🛠️ Tech Stack

| Technology | Purpose |
| ---------- | ------- |
| **React 19** | Modern Frontend Library |
| **Vite** | Blazing fast development build tool |
| **Bun** | Ultra-fast JavaScript runtime & package manager |
| **CSS3** | Vanilla CSS styling for custom, sleek UI |
| **LocalStorage** | Browser-based data persistence |

---

## 📂 Project Structure

```text
React_Todo_List
├── public/
│   └── Todo_full.svg
├── src/
│   ├── project/
│   │   └── Todo/
│   │       ├── Todo.css
│   │       ├── Todo.jsx
│   │       ├── TodoDate.jsx
│   │       ├── TodoForm.jsx
│   │       ├── TodoList.jsx
│   │       └── TodoLocalStorage.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── bun.lock
├── eslint.config.js
├── package.json
├── vercel.json
├── vite.config.js
└── README.md
```

---

## ⚙️ Installation & Setup

This project uses **Bun** as its package manager for ultra-fast installations and script execution.

1. **Clone the repository**
   ```bash
   git clone https://github.com/jaypatel-tech116/Todo_List.git
   ```

2. **Navigate to the project directory**
   ```bash
   cd react-todo-list
   ```

3. **Install dependencies**
   ```bash
   bun install
   ```

4. **Run the development server**
   ```bash
   bun run dev
   ```

5. **Build for production**
   ```bash
   bun run build
   ```

---

## ☁️ Deployment (Vercel)

This project is configured for seamless deployment on **Vercel** using Bun. A `vercel.json` file is included in the root directory:

```json
{
  "buildCommand": "bun run build",
  "installCommand": "bun install",
  "framework": "vite"
}
```

Simply push your code to a GitHub repository, link it to Vercel, and the project will deploy automatically!

---

## 🎯 How It Works

1. Enter a task in the input field.
2. The task is added to the React state and rendered instantly.
3. Behind the scenes, the list is synchronized to `localStorage`.
4. When you reopen or refresh the page, the initial state is loaded securely from `localStorage`.

---

## 📈 Future Improvements

- [ ] Edit existing tasks
- [ ] Add task priority levels (High, Medium, Low)
- [ ] Drag and drop task reordering
- [ ] Dark / Light mode toggle
- [ ] Task filtering (All, Active, Completed)

---

## 👨‍💻 Author

**Jay Patel**

- Computer Engineering Student – Gujarat Technological University (GTU)
- MERN Stack Developer
- Ahmedabad, India

🌐 **GitHub:** [jaypatel-tech116](https://github.com/jaypatel-tech116)

---

## ⭐ Support

If you found this project helpful or learned something new, please consider giving it a **⭐ on GitHub**!
