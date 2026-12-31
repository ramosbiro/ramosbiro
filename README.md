Read in [Portuguese 🇧🇷](./README.pt-br.md)

# Leandro Augusto Ramos de Lima

**Senior Full Stack Developer · Network & Infrastructure Specialist**
Laravel · Vue · Inertia · DevOps · Mission-critical systems

📍 Mogi das Cruzes, SP — Brazil &nbsp;|&nbsp; ✉️ [ramosbiro@gmail.com](mailto:ramosbiro@gmail.com) &nbsp;|&nbsp; 📞 [+55 11 94730-6322](https://wa.me/5511947306322) &nbsp;|&nbsp; 🔗 [LinkedIn](https://www.linkedin.com/in/ramosbiro) &nbsp;|&nbsp; 🗂️ [Portfolio](https://ramosbiro.github.io/)

📄 Resume (PDF): [English](./Resume-Leandro-Ramos-FullStack-2026-EN-US.pdf) · [Português](./Curriculo-Leandro-Ramos-FullStack-2026-PT-BR.pdf)

| **14 years** | **120+ modules** | **217 countries** | **4 degrees** |
|:---:|:---:|:---:|:---:|
| building mission-critical systems at PMESP | in the government management platform | with offline maps and routing in Vrumbi | technology + 3 teaching degrees |

---

### 🚀 Professional profile

Software development and infrastructure specialist with 20+ years in technology — 14 of them at the São Paulo State Military Police (PMESP) as a full stack developer of internal mission-critical systems that support the administrative and operational management of policing across the State.

I work end to end: from business rules to code, from database to server, from network to deploy.

---

### 💻 Skills

| Area | Technologies |
|---|---|
| **Back-end** | PHP 8 · Laravel 13 · Livewire · Inertia.js · Python · Queues (Redis/Horizon) |
| **Front-end** | Vue 3 · TypeScript · JavaScript · Tailwind CSS · Alpine.js · Angular |
| **Mobile** | Android (Kotlin, Java) · Jetpack Compose · Wear OS · Capacitor · Flutter/Dart |
| **Data** | SQL · MySQL · MariaDB · PostgreSQL · SQL Server · Modeling & tuning |
| **DevOps** | Docker · GitHub Actions (CI/CD) · Nginx · Apache · Linux · Windows Server · Active Directory/GPO · Cloudflare Workers |
| **Networking** | Design & deployment · Routing · Firewalls · VPN · Structured cabling |
| **Linux** | Servers · GTK · Wayland and X11 · D-Bus · udev and polkit · .deb and .rpm packaging |
| **Geo** | MapLibre GL · PMTiles · OpenStreetMap · GIS |
| **3D** | AutoCAD · Autodesk Inventor · SolidWorks · Fusion 360 · Cinema 4D · Blender · 3ds Max · Maya · Mechanism simulation · 3D printing (modeling) |

---

### 💼 Professional experience

#### São Paulo State Military Police (PMESP)
*Senior Full Stack Developer · Network & Infrastructure Specialist* — **Nov 2012 – present**

- **Modular government management platform (internal project).** Public-sector ERP with 120+ modules and 200+ screens, with access control by role, unit and hierarchy. Administrative: personnel, duty rosters, vacation planning, call plans, document protocol, scheduling and official bulletins. Operational: planning, operations and major events (Elections, Summer Operation), results, force maps and BI dashboards. *Stack: Laravel 13, PHP 8.5, Inertia, Vue 3, MariaDB, Redis, Docker and CI/CD with GitHub Actions.*
- **2026 Elections (first round and runoff).** Complete system for the operation: polling places, personnel enrollment and duty rosters, management dashboards and a comparison between rounds. For the missions, real-time tracking built in days to replace spreadsheets, with a workflow by command level, date and stage rules and an auditable history.
- **Institutional and services intranet portal (internal project).** Custom CMS with editable pages, versioning, auditing and a restorable recycle bin; operational map with official data layers; integration with public safety datasets; automated backups and alert monitoring.
- **Infrastructure, networking and security.** Physical and logical design and deployment of high-availability networks; Linux and Windows servers, Active Directory and file shares; defensive cybersecurity: hardening, monitoring and vulnerability mitigation.
- **Awards.** Personal Merit Award (Láurea de Mérito Pessoal), 1st Degree, its highest level, and certificate of honor from the Commander-General of PMESP for distinguished service (both Nov 2026).

---

### 🧩 Projects

**All of them with pictures at [ramosbiro.github.io](https://ramosbiro.github.io/).** In each repository, "How it is built" tells the architecture, the engineering decisions, the numbers, the security and the limits of the project.

#### Linux, open source

- **[TuxKeys](https://github.com/ramosbiro/tuxkeys) — full on-screen keyboard.** Virtual keyboard, touchpad and gamepad created in the kernel through uinput; about 600 layouts read from XKB; focused-field detection through AT-SPI; local speech to text with Vosk. 81 languages, 101 tests. **Built in** Python, GTK 3, Cairo, Wayland, XKB, uinput, libinput, Vosk and D-Bus. [🌐 Try it in the browser](https://ramosbiro.github.io/tuxkeys/) · [⬇️ Download](https://github.com/ramosbiro/tuxkeys/releases/latest) · [🔧 How it is built](https://github.com/ramosbiro/tuxkeys/blob/main/TECHNOLOGY.md)
- **[TuxStyle](https://github.com/ramosbiro/tuxstyle) — the whole look of a Linux desktop in one program** *(new)*. Translates a single visual description to KDE, GNOME, Xfce and other desktops, rootless and reversible. 43 GLSL effects: the same shader runs in the preview and in the window manager. **Built in** Python, GTK, WebKit, JavaScript, SVG, KWin, Aurorae and D-Bus. [🌐 Try it in the browser](https://ramosbiro.github.io/tuxstyle/) · [⬇️ Download](https://github.com/ramosbiro/tuxstyle/releases/latest) · [🔧 How it is built](https://github.com/ramosbiro/tuxstyle/blob/main/TECHNOLOGY.md)
- **[TuxVolt](https://github.com/ramosbiro/tuxvolt) — a hardware control center for Linux.** Sensor readings from hwmon, DRM and NVML without waking the discrete GPU; power limit (TDP), fans and firmware through D-Bus and polkit; the machine in 3D, colored by temperature. **Built in** Python, GTK, WebKit, WebGL (three.js, GLSL), sysfs, hwmon, D-Bus, InputPlumber and HID. [🌐 Site](https://ramosbiro.github.io/tuxvolt/) · [🔧 How it is built](https://github.com/ramosbiro/tuxvolt/blob/main/TECHNOLOGY.md)
- **[TuxFiles](https://github.com/ramosbiro/tuxfiles) — a file manager that is the same on every Linux** *(new)*. Atomic copies, with block cloning on Btrfs and XFS, and a core separate from the interface. **Built in** C++20, Qt 6, QML, D-Bus and UDisks2. [🔧 How it is built](https://github.com/ramosbiro/tuxfiles/blob/main/TECHNOLOGY.md)
- **[TuxGrip](https://github.com/ramosbiro/tuxgrip) — controllers of gaming handhelds** *(beta)*. Decodes 64-byte HID reports through hidraw, fuses gyroscope and accelerometer with a Mahony filter, and isolates root access in a helper with a closed list of settings. **Built in** Python, hidraw, sysfs, polkit, JavaScript and SVG. [🌐 Try it in the browser](https://ramosbiro.github.io/tuxgrip/) · [⬇️ Download](https://github.com/ramosbiro/tuxgrip/releases/latest) · [🔧 How it is built](https://github.com/ramosbiro/tuxgrip/blob/main/TECHNOLOGY.md)
- **[TuxGrid](https://github.com/ramosbiro/tuxgrid) — snap layouts for KDE Plasma** *(new)*. 14 layouts, neighboring edges resized together, touch and mouse. **Built in** QML, JavaScript and Python, as a KWin script. [🌐 Try it in the browser](https://ramosbiro.github.io/tuxgrid/) · [⬇️ Download](https://github.com/ramosbiro/tuxgrid/releases/latest) · [🔧 How it is built](https://github.com/ramosbiro/tuxgrid/blob/main/TECHNOLOGY.md)

#### Android and Wear OS

- **[Vrumbi](https://github.com/ramosbiro/vrumbi) — GPS that works offline.** PMTiles vector maps of 217 countries and BRouter routes computed on the device; 3D navigation with voice, OBD2 and a local language model (LiteRT). One codebase builds three apps; 280+ releases. **Built in** JavaScript with Capacitor, Java, Kotlin, MapLibre GL, BRouter and Cloudflare. [🌐 Site](https://ramosbiro.github.io/vrumbi/) · [🔧 How it is built](https://github.com/ramosbiro/vrumbi/blob/main/TECHNOLOGY.md)
- **[Vrumbi Clima](https://github.com/ramosbiro/vrumbi-clima) — weather forecast** *(beta)*. Average of ECMWF, GFS, ICON, GEM, Météo-France and UKMO, corrected by airport observations (METAR); animated radar and widgets updated in the background (WorkManager). **Built in** JavaScript with Capacitor, Java and MapLibre GL. [🌐 Site](https://ramosbiro.github.io/vrumbi-clima/) · [⬇️ Download](https://github.com/ramosbiro/vrumbi-clima/releases/latest) · [🔧 How it is built](https://github.com/ramosbiro/vrumbi-clima/blob/main/TECHNOLOGY.md)
- **[Vrumbi Treino](https://github.com/ramosbiro/vrumbi-treino) — GPS workouts** *(beta)*. Foreground service that survives the app being closed, rejection of bad GPS readings, and heart rate over Bluetooth LE or from the watch. **Built in** JavaScript, Capacitor, Kotlin, Wear OS and Health Connect. [🔧 How it is built](https://github.com/ramosbiro/vrumbi-treino/blob/main/TECHNOLOGY.md)
- **[Wakedrim](https://github.com/ramosbiro/wakedrim) — alarm clock** *(beta)*. Exact, individual scheduling per alarm, ringing after a restart even before the first unlock; synchronized Wear OS app. 52 languages. **Built in** Kotlin Multiplatform and Compose. [🌐 Site](https://ramosbiro.github.io/wakedrim/) · [⬇️ Download](https://github.com/ramosbiro/wakedrim/releases/latest) · [🔧 How it is built](https://github.com/ramosbiro/wakedrim/blob/main/TECHNOLOGY.md)
- **[Urnapad](https://github.com/ramosbiro/urnapad) — voting notebook for the whole world** *(beta)*. A single engine for 79 countries, 73 languages and 6 ways of voting, with data validated at build time and its own PDF generator. **Built in** JavaScript with Capacitor. [🌐 Site](https://ramosbiro.github.io/urnapad/) · [⬇️ Download](https://github.com/ramosbiro/urnapad/releases/latest) · [🔧 How it is built](https://github.com/ramosbiro/urnapad/blob/main/TECHNOLOGY.md)

---

### 🎓 Education

- **Technologist Degree in Systems Analysis and Development** — Braz Cubas University Center · 2023 – 2024
- **Teaching Degree (Licentiate) in Mathematics** — Cidade Verde University Center (UniCV) · 2025 – 2026
- **Teaching Degree (Licentiate) in Physics** — Cidade Verde University Center (UniCV) · 2025 – 2026
- **Teaching Degree (Licentiate) in Biological Sciences** — Cidade Verde University Center (UniCV) · 2025 – 2026
- **IT Technician (vocational technical degree)** — UMCTEC Technical School, University of Mogi das Cruzes · 2008

### 👨‍🏫 Teaching

- **Technology Instructor — Eurodata** (Jan 2008 – Apr 2013). Basic, advanced and technical courses: hardware, software and operating systems, networking, programming logic, web projects and databases, 3D modeling and animation; virtual prototyping and mechanism simulation in Autodesk Inventor (command-driven motion, collision and load analysis), the mechanical design basis of robotics.
- **Approved in public examination for Mathematics Teacher — São Paulo State Department of Education.** Competitive exam and credentials review, middle and high school (homologated Jul 2024).

### 🌟 Technical strengths

- **Network designer:** complex topologies and full deployment, from hardware to protocol.
- **Linux specialist:** 20+ distributions (NixOS, Gentoo, Arch, Debian, RHEL), hardening and kernel tuning.
- **Performance:** system optimization for high-performance workstations.
- **3D modeling, simulation & animation:** objects, meshes and assemblies; motion, collision and load simulation; parts for 3D printing and robotics prototyping.
- **3D interior & architectural visualization:** objects, characters and realistic environments, rendering and camera walkthrough animation.
- **Hardware & IoT:** electronics, RC models (auto/aero), hardware/software integration and electronic circuits.

### 📜 Certifications and courses

- **PMESP:** Artificial Intelligence Applied to Public Safety (COPOM, Aug 2026) · Fire Brigade
- **Udemy:** Angular 9 Essentials · Python 3 · Git and GitHub for Beginners with Real Projects · Network Administration – Linux 101 · Introduction to the Linux Operating System · The History of Linux · Complete Power BI · Entrepreneurship and Small Business Administration · WordPress · Elementor
- **Prodesp:** SP Sem Papel (paperless government)
- **Dasol:** Welding and soldering, 4-month in-company course (stick, oxy-acetylene, silver brazing and electronic circuits)
- **Microlins:** Administration

### 🌐 Languages

Portuguese — native · English — technical (reading and documentation)
