# FreshFind
A community-powered platform for real-time food access in underserved communities.
FreshFind helps residents of food deserts locate nearby food resources — pantries, soup kitchens, mobile produce vans, bodegas, and street vendors — updated live by the community, for the community.

🌍 The Problem
19 million Americans live in food deserts. 1.3 million of them are in New York City alone.
When grocery stores leave low-income neighborhoods, residents are left relying on fast food and non-nutritious alternatives. Food pantries and soup kitchens exist, but they're hard to find, frequently move, and have no reliable way to communicate their hours or availability.
People sacrifice time, money, and energy just to meet a basic human need.

✨ Features
Feature Description 📍 Real-Time Locations: Pantries, soup kitchens, bodegas, street vendors, and mobile produce vans — updated live. 🕐 Hours & Availability: See exactly when each resource is open; community members post status updates instantly🌐 Multilingual Support: Use the app in your preferred language — accessible to non-English speakers🚶 Distance Filter: Filter results by walking or driving distance👤 Anonymous Updates: Post open/closed/low-stock with no account required — dignity and privacy by default📱 Multi-Platform Access: Mobile web, community kiosks, and SMS fallback for users without smartphones

🎯 Who It's For

Residents of low-income neighborhoods with limited food access
Non-English speaking community members
People without smartphones (via SMS fallback)
Food pantry and soup kitchen volunteers who want to share updates
Community organizations working on food security


🛠️ Tech Stack

(Planned — Phase 1 is research & design)


Frontend: Progressive Web App (PWA) — works on 2G, no app store needed
Backend: Node.js / Express
Database: PostgreSQL with PostGIS for geospatial queries
Crowdsourcing: Anonymous, account-free community updates
Localization: i18n multilingual support (English, Spanish, French, Haitian Creole, Chinese, and more)
SMS Fallback: Twilio integration for feature-phone access

🗺️ Project Roadmap
Phase 1 — Discover (Weeks 1–2)

 Research how food pantries operate and communicate
 Interview community members and pantry staff
 Map failure points of existing tools (USDA Locator, Google Maps, Yelp)

Phase 2 — Design (Weeks 3–4)

 Low-fidelity paper prototypes
 Accessibility and multilingual design walkthrough
 Icon-first navigation system (no text literacy required)

Phase 3 — Evaluate (Weeks 5–6)

 High-fidelity Figma prototype
 Seed with NYC open food access data
 Usability testing with target users

🧠 Design Principles
Dignity by default. No login required. No personal data collected. Anyone can contribute.
Meet users where they are. Whether someone is on a smartphone, a shared library computer, a community kiosk, or an old flip phone — FreshFind works.
Community as infrastructure. Inspired by Waze-style crowdsourcing, FreshFind trusts residents to be the most reliable, real-time source of information about their own neighborhoods.
Accessibility over aesthetics. Icon-first navigation, voice input/output, and low-bandwidth optimization come before visual polish.

💡 Why Existing Tools Fall Short
ToolGapUSDA Food Desert LocatorRarely updated, English-only, no real-time statusGoogle Maps / YelpOnly indexes commercial restaurants — pantries and soup kitchens are invisibleGeneral crowdsourcing appsNot food-specific; no categories for pantries, mobile vendors, or street food

🤝 Contributing
FreshFind is in early-stage research and design. Contributions, feedback, and lived experience are all welcome.

Fork the repo
Create a feature branch (git checkout -b feature/your-idea)
Commit your changes (git commit -m 'Add your idea')
Push to the branch (git push origin feature/your-idea)
Open a Pull Request

📚 References

USDA Food Access Research Atlas
Gruber, M. (2026). Food Deserts Statistics: Verified 2026 Data. Worldmetrics.
Escoffier Team. (2025). Food Deserts: An Analysis of Their Prevalence in the U.S. Auguste Escoffier School of Culinary Arts.

👤 Author
Fred Joseph — HCI Project, CSE 400
SUID: 2015596931

FreshFind is an HCI course project exploring how human-centered design can address food insecurity in underserved communities.
