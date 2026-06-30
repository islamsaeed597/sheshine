<div align="center">
  <img height="200" src="https://media.giphy.com/media/3o7TKSjRrfIPjeiVyM/giphy.gif" alt="E-Commerce Banner" />
</div>

###

<div align="center">
  <a href="https://linkedin.com/in/islamsaaedy" target="_blank">
    <img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&logoColor=white&labelColor=&style=for-the-badge" height="25" alt="linkedin logo" />
  </a>
  <a href="mailto:islamsaeed597@gmail.com" target="_blank">
    <img src="https://img.shields.io/static/v1?message=Gmail&logo=gmail&label=&color=D14836&logoColor=white&labelColor=&style=for-the-badge" height="25" alt="gmail logo" />
  </a>
  <a href="https://wa.me/201026237058" target="_blank">
    <img src="https://img.shields.io/static/v1?message=WhatsApp&logo=whatsapp&label=&color=25D366&logoColor=white&labelColor=&style=for-the-badge" height="25" alt="whatsapp logo" />
  </a>
</div>

###

<h1 align="center">✨ SheShine E-Commerce Platform ✨</h1>

<p align="center">
  <strong>A full-stack, scalable, and modern E-Commerce solution built with a monorepo architecture.</strong>
</p>

###

<h3 align="left">🛒 About The Project</h3>

<p align="left">
SheShine is a comprehensive online shopping platform featuring a responsive customer storefront and a powerful administrative dashboard. Built with modern web technologies, it handles everything from product variants to secure checkout and real-time updates.<br><br>
- 🛍️ <strong>Dynamic Storefront:</strong> Intuitive UI for browsing products, filtering by categories, viewing detailed product pages, and managing a seamless cart experience.<br>
- 🛡️ <strong>Role-Based Dashboards:</strong> Fully protected routes for <strong>Admin</strong> and <strong>Employee</strong> roles. Manage users, update main page UI components, and oversee inventory seamlessly.<br>
- 📦 <strong>Advanced Product Management:</strong> Support for complex product variants, nested categories, and image uploads.<br>
- ⚡ <strong>Real-time Features:</strong> Integrated <strong>Socket.io</strong> for instantaneous notifications and updates across the platform.<br>
- 🐳 <strong>Containerized:</strong> Production-ready Docker orchestration with <code>docker-compose</code> and multi-stage builds.
</p>

###

<h3 align="left">🎨 Frontend Architecture</h3>

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original-wordmark.svg" height="40" alt="react" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-original-wordmark.svg" height="40" alt="tailwind" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vitejs/vitejs-original.svg" height="40" alt="vite" />
  <img width="12" />
  <img src="https://img.shields.io/badge/Framer_Motion-black?style=flat-square&logo=framer&logoColor=white" height="30" alt="framer-motion" />
  <img width="12" />
  <img src="https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white" height="30" alt="axios" />
  <img width="12" />
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=react-router&logoColor=white" height="30" alt="react-router" />
</div>

<p align="left">
The frontend is built using <strong>React</strong> and <strong>Vite</strong> for exceptional performance. It uses <strong>Tailwind CSS</strong> for rapid, responsive UI development and <strong>Framer Motion</strong> for engaging micro-animations. State management is handled gracefully using React Context (CartContext), with Toastify for user feedback.
</p>

###

<h3 align="left">⚙️ Backend Architecture</h3>

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original-wordmark.svg" height="40" alt="nodejs" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/express/express-original-wordmark.svg" height="40" alt="express" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original-wordmark.svg" height="40" alt="mysql" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sequelize/sequelize-original.svg" height="40" alt="sequelize" />
  <img width="12" />
  <img src="https://img.shields.io/badge/Socket.io-black?style=flat-square&logo=socket.io&logoColor=white" height="30" alt="socketio" />
  <img width="12" />
  <img src="https://img.shields.io/badge/JWT-black?style=flat-square&logo=JSON%20web%20tokens&logoColor=white" height="30" alt="jwt" />
</div>

<p align="left">
The robust REST API relies on <strong>Express.js</strong> and <strong>Node.js</strong>. It connects to a <strong>MySQL</strong> database using the <strong>Sequelize ORM</strong>, which strictly enforces relationships between Users, Profiles, Products, Categories, and Variants. Authentication is secured via <strong>JWT</strong> and <strong>bcrypt</strong>, while file uploads are handled seamlessly by <strong>Multer</strong>.
</p>

###

<h3 align="left">🚀 Deployment & DevOps</h3>

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original-wordmark.svg" height="40" alt="docker" />
  <img width="12" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" height="30" alt="vercel" />
</div>

<p align="left">
The project is architected as a workspace monorepo. It features a streamlined, multi-stage <code>Dockerfile</code> for optimized production builds and a <code>docker-compose.yml</code> file to easily orchestrate the application, map volume uploads, and handle environment configurations instantly.
</p>

###

<h3 align="left">📦 Project Structure</h3>

```text
SheShine/
├── Backend/               # Express.js REST API
│   ├── Config/            # Database connection & Environment setups
│   ├── Controllers/       # Core business logic (Users, Products, Main Page)
│   ├── Models/            # Sequelize Schemas & relational associations
│   ├── Middleware/        # JWT Authentication, Role Guards, Error Handlers
│   ├── Routing/           # Modular Express Routes
│   └── index.js           # Server initialization & Socket.io setup
│
├── FrontEnd/              # React + Vite Single Page Application
│   ├── src/
│   │   ├── components/    # Reusable UI components segmented by role (Admin, Users)
│   │   ├── Layout/        # Shared view layouts (AdminLayout, EmployeeLayout, UsersLayout)
│   │   ├── context/       # Global state providers (e.g., CartContext)
│   │   └── App.jsx        # App routing and route protection
│
├── docker-compose.yml     # Orchestrates Docker containers
├── Dockerfile             # Multi-stage build instructions
└── package.json           # Root workspace configuration
```

###

<h3 align="left">🔥 Getting Started</h3>

<p align="left">
1. <strong>Clone the Repository:</strong>
</p>

```bash
git clone https://github.com/IslamSaeed59/Stor-sheshine.git
cd Stor-sheshine
```

<p align="left">
2. <strong>Install Dependencies:</strong> (Utilizing npm workspaces)
</p>

```bash
npm install
```

<p align="left">
3. <strong>Environment Configuration:</strong>
Ensure a <code>.env</code> file is present in the <code>Backend</code> directory containing:
</p>

```env
DATABASE_URL=mysql://user:pass@localhost:3306/sheshine_db
JWT_SECRET=your_super_secret_key
```

<p align="left">
4. <strong>Run Development Environment:</strong>
</p>

```bash
cd Backend
npm run dev
```
*(This uses concurrently to launch both the Express backend and Vite frontend)*

<p align="left">
5. <strong>Run with Docker:</strong>
</p>

```bash
docker-compose up --build
```

###

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer&text=Developed%20with%20❤️%20by%20Eslam%20Saeed&fontSize=16&fontAlignY=40" />
</div>
