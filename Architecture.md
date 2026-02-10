# 🛠️ Technical Architecture

**AyurVardan** is built on a modern, type-safe web stack designed for scalability and performance.

## 🏗️ Stack Overview

| Layer | Technology | Description |
| :--- | :--- | :--- |
| **Language** | **TypeScript** | Ensures type safety, reduces runtime errors, and improves code maintainability. |
| **Markup** | **HTML5** | Semantic structure for accessibility and SEO. |
| **Styling** | **CSS3 / SASS** | Modular styling for a responsive, "Mobile-First" design. |
| **AI Integration** | **API Calls** | The frontend communicates with AI endpoints for symptom analysis and image recognition. |

## 📂 Folder Structure

```text
/src
  /assets        # Images, icons, and static files
  /components    # Reusable UI elements (Buttons, Cards, Modals)
  /core          # Core business logic and type definitions
  /services      # API services (Auth, Data Fetching, AI)
  /views         # Main page layouts (PatientDashboard, DoctorPortal)
  index.ts       # Entry point