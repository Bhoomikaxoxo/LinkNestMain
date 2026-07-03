<div align="center">
  <img src="Link icon.png" alt="LinkNest Logo" width="120" />
  <h1>🌌 LinkNest</h1>
  <p><em>Your ideas and bookmarks, mapped as a cosmic constellation.</em></p>
  
  <p>
    <a href="#features">Features</a> •
    <a href="#tech-stack">Tech Stack</a> •
    <a href="#installation">Installation</a> •
    <a href="#architecture">Architecture</a>
  </p>
</div>

---

**LinkNest** is a premium, visual-first bookmarking and knowledge organization platform. Instead of burying your important links in endless folders or basic lists, LinkNest visualizes your data as an interactive, force-directed network graph. It transforms your saved resources into a digital universe where categories act as "hubs" and individual links orbit them like satellites. 

Built with an extreme focus on aesthetics, LinkNest features a glassmorphic dark-mode UI, smooth micro-animations, and real-time syncing.

## ✨ Features

- **The Constellation Map (D3.js)** 🪐
  - Interactive, physics-based network graph mapping your links to their parent categories.
  - Hardware-accelerated floating CSS animations for a "breathing" space effect.
  - Hover over nodes to see tooltips; double-click a link node to open it instantly.

- **Dynamic Data Management** 📂
  - **Categories**: Create and edit categories with custom SVG icons and gradient colors. Deleting a category automatically moves all nested links to the Trash.
  - **Links**: Save URLs with automatic metadata fetching (if supported). Tag them as Favorites, edit them, or send them to the Trash.
  - **Trash System**: Soft-delete system. Links and categories are moved to a Trash view where they can be permanently deleted or restored.

- **Export & Portability** 📄
  - **PDF Export**: Generate a pixel-perfect, paginated A4 PDF document containing all your saved links and metadata for offline backup or sharing.

- **Premium User Profile & Security** 🛡️
  - **Live Statistics**: The profile modal dynamically tracks your "Universe" metrics: Total Links, Categories, Favorites, Connections, and raw Storage Used.
  - **Session Management**: Track and view all active login sessions across devices in real-time, including accurate `Active now` / `Inactive` states.
  - **Authentication**: Secure Email/Password and Google OAuth sign-in via Firebase Auth.
  - **Account Control**: Flows for updating passwords and a secure, permanent account deletion popup.

- **Aesthetic Glassmorphism UI** 🔮
  - Vibrant neon color palettes, deep space backgrounds, and frosted glass panels (`backdrop-filter`).
  - Seamless, single-page application (SPA) feel with smooth transitions between the Home, All Links, Favorites, and Trash views.

## 🛠️ Tech Stack

LinkNest is built to be lightning-fast and dependency-light on the frontend, heavily leveraging modern Web APIs and Firebase for the backend.

**Frontend:**
- **HTML5 & Vanilla JavaScript**: No heavy frameworks. Pure, performant JS.
- **CSS3 Variables & Grid/Flexbox**: Custom-built styling system (no Tailwind/Bootstrap). 
- **D3.js (Data-Driven Documents)**: Powers the physics engine and rendering of the constellation graph.

**Backend & Data (Firebase):**
- **Firebase Authentication**: Handles secure user sign-in and session persistence.
- **Cloud Firestore**: NoSQL document database. Fully utilizes real-time `onSnapshot` listeners so any changes made on one device instantly reflect everywhere without a page reload.

## 🚀 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Bhoomikaxoxo/LinkNestMain.git
   cd LinkNestMain
   ```

2. **Configure Firebase:**
   - LinkNest requires a Firebase project to function.
   - You must enable **Authentication** (Email/Password & Google) and **Firestore Database**.
   - Note: The current repository includes a Firebase configuration block inside `index.html` and `dashboard.html`. For a production deployment, replace this with your own project's `firebaseConfig` object.

3. **Run Locally:**
   Because LinkNest uses ES Modules (`<script type="module">`), you cannot simply double-click the HTML file. You must serve it over a local web server.
   
   Using Python:
   ```bash
   python3 -m http.server 3000
   ```
   Or using Node (`npx`):
   ```bash
   npx serve .
   ```
   Then open `http://localhost:3000` in your browser.

## 📂 Project Structure

- `index.html` - The landing page and authentication portal (Login/Signup).
- `dashboard.html` - The core application interface (Graph, Sidebar, Modals, Profile).
- `Link icon.png` - Project logo and favicon assets.

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
