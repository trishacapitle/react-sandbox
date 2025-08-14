````markdown
# React Sandbox

A single React application containing multiple small projects and experiments.\\
Each mini project is accessible via its own route or navigation link.\\
All share the same dependencies for easier maintenance.

## 🚀 Getting Started (Vite)

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/react-sandbox.git
   cd react-sandbox
````

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Run the application**

   ```bash
   npm run dev
   ```

4. **Open in browser**

   The terminal will show a local development URL, usually:

   ```
   http://localhost:5173
   ```

## 📂 Structure

```
src/
├── projects/
│   ├── ProjectOne/
│   │   ├── index.jsx
│   │   └── styles.css
│   ├── ProjectTwo/
│   │   ├── index.jsx
│   │   └── styles.css
│   └── ...
├── App.jsx
├── main.jsx
└── ...
```

* All projects are located in `src/projects/`
* Each project has its own folder for separation.
* Navigation between projects is handled by React Router.

## 📜 Mini Projects List

| Project Name | Route          | Description       |
| ------------ | -------------- | ----------------- |
| Project One  | `/project-one` | Short description |
| Project Two  | `/project-two` | Short description |

*(Update this table as you add more projects)*

## 🛠 Tech Stack

* [React](https://react.dev/)
* JavaScript (ES6+)
* [Vite](https://vitejs.dev/) for build and dev server
* [React Router](https://reactrouter.com/) for navigation
* CSS Modules / TailwindCSS (optional)
* Additional libraries depending on project needs

## ➕ Adding a New Mini Project

1. Create a new folder inside `src/projects/`.

   ```bash
   mkdir src/projects/MyNewProject
   ```
2. Add your component file:

   ```jsx
   // src/projects/MyNewProject/index.jsx
   export default function MyNewProject() {
     return <div>My New Project</div>;
   }
   ```
3. Add a route in `App.jsx`:

   ```jsx
   import MyNewProject from './projects/MyNewProject';

   <Route path="/my-new-project" element={<MyNewProject />} />
   ```
4. Add the project to navigation and update the table in this README.

## 💡 Purpose

* Centralized React playground for experiments and learning.
* No repeated dependencies per project.
* Easy to add, remove, or modify mini projects.

## 📄 License

MIT License

```
```
