# Emergency Share - Command Dashboard

A modern, responsive, and high-fidelity Emergency SOS & Telemetry Tracking Command Dashboard designed to manage critical emergency situations in real-time. Built with a tactical dark interface, this dashboard simulates live GPS tracking, provides AI-powered medical distress recommendations, maintains an emergency contacts directory, and hosts a first-aid guide.

![Emergency Share Dashboard Mockup](https://raw.githubusercontent.com/enabhinavtparihar/emeshare-app/main/screenshot.png) *(Note: Add your actual application screenshot here after deploying)*

## 🚀 Features

### 1. 🚨 Live Mock SOS Trigger
* Simulate a mobile SOS distress signal with custom reporter names, medical contexts/speech indicators, and precise GPS coordinates (Latitude/Longitude).
* Automated priority scoring and real-time incident queue updates.

### 2. 🗺️ Live Dynamic Mapping (Telemetry Layer)
* Immersive mapping using **Leaflet.js** that visualizes telemetry data directly on an interactive map.
* Live-streams location coordinates by simulating small continuous shifts in reporter locations to mimic movement in real-time.
* Supports switching between multiple map providers:
  * *CartoDB Dark Matter* (Tactical Dark)
  * *CartoDB Voyager* (Light Canvas)
  * *Standard OpenStreetMap*

### 3. 🧠 Real-Time AI Threat Intelligence
* Analyzes text contexts to automatically classify emergencies into distinct categories (e.g., Medical Distress, Law Enforcement Threats, Fire Hazards).
* Sets priority/severity levels and recommends immediate action points for operators and responders.

### 4. 📞 Emergency Contacts Directory
* Manage a list of trusted emergency contacts (add/remove contacts with relation and phone number details).
* Simulates location sharing broadcasts to all registered contacts instantly via SMS/Email protocols during active SOS triggers.

### 5. 💬 AI Support & First Aid Guide
* A conversational chat assistant loaded with preset quick-triage options.
* Instant step-by-step guidance for life-saving protocols like:
  * Cardiopulmonary Resuscitation (CPR)
  * First Degree & Deep Burns care
  * Stroke Recognition (F.A.S.T.)

### 6. 👤 Medical Identity Card & Themes
* Set up blood group, medication lists, and allergy alerts.
* Choose between multiple aesthetic dashboards:
  * **Tactical Dark** (High contrast military blue/dark mode)
  * **Charcoal Dark** (Sleek deep gray mode)
  * **Light Canvas** (Clean daylight mode)
* Auditory alert pings and customizable telemetry refresh rate controls.

---

## 🛠️ Technology Stack
* **Frontend Structure:** HTML5 (Semantic Structure)
* **Styling & Theme Engine:** Tailwind CSS (via CDN)
* **Interactive Map Layer:** Leaflet.js (Map rendering & marker controls)
* **Aesthetics & Micro-interactions:** CSS Transitions, Keyframe Animations, Glassmorphism
* **Logic Layer:** Pure Vanilla JavaScript (Client-side simulation, SPA routing, Audio Synthesis API)

---

## 💻 How to Run Locally

Since this application is a single-page application built entirely with vanilla HTML, CSS, and JavaScript, it has **zero external dependencies** to install.

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/enabhinavtparihar/emeshare-app.git
   cd emeshare-app
   ```

2. **Open in Browser:**
   * Double-click `index.html` to open it directly in any modern web browser.
   * Or run a simple local development server:
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js (npx)
     npx serve .
     ```
   * Open `http://localhost:8000` (or the port specified) in your browser.

---

## 🧑‍💻 Contributing
Contributions to improve simulation logic, styling aesthetics, or add offline capabilities are welcome! Please open an issue or submit a pull request.

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
