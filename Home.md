# Project Presentation: Umbrel

### What is Umbrel?
[Umbrel](https://github.com/getumbrel/umbrel) is an elegant, plug-and-play personal home server OS. It is designed to be highly accessible, allowing anyone to easily run self-hosted apps like Nextcloud, Pi-hole, Bitcoin/Lightning nodes, or OpenClaw directly from their home, managed through a beautiful web-based dashboard and app store.

### How alive is the project?
The project is intensely active and very much "alive". It currently boasts over 11,200 stars and 750+ forks on GitHub. The community is highly engaged, and the core team pushes new commits and updates regularly (the latest commits were pushed just a few days ago). There is a steady flow of both feature requests and merged pull requests, meaning communication with maintainers should be viable for our upcoming fixes.

### How important is it?
Umbrel plays a vital role in the modern self-hosting movement. In an era where users' data and privacy are heavily controlled by massive tech conglomerates and cloud providers, Umbrel democratizes self-hosting. It abstracts away the complex command-line setups typically required for home servers, making privacy, data ownership, and decentralized networks (like Bitcoin) accessible to everyday users.

### What is it suitable for?
It is perfect for setting up a dedicated personal server using hardware like a Raspberry Pi or an old Ubuntu/Debian machine. Its main purpose is to serve as an "App Store" for self-hosting. Users can deploy Dockerized applications in a single click, manage their storage, and access their server globally via Tor or Tailscale without needing advanced networking knowledge.

### What are the technologies involved?
Umbrel's ecosystem relies on modern web and containerization technologies:
* **Languages:** TypeScript and JavaScript are the primary programming languages.
* **Frontend:** React with Tailwind CSS, utilizing tRPC for type-safe API calls.
* **Backend:** Node.js (via the `umbreld` daemon).
* **Infrastructure:** Docker and Docker Compose (all apps in the Umbrel App Store are containerized).

### Is the project in a development phase or a maintenance/evolution phase?
The project is strongly in an **evolution and active development phase**. The core OS is stable, but the team is constantly expanding its underlying architecture, updating the UI, adding support for new hardware architectures, and extending the API. 

### Are there many issues to fix?
Yes, the main repository currently has over 400 open issues. These range from simple UI tweaks and bug fixes to more complex feature requests (such as scheduling server restarts or enhancing dashboard widgets), providing plenty of excellent candidates for us to choose our 3 issues from.

### Issues Being Resolved

- [Issue #2041](https://github.com/CmMesquita/umbrel_fork/wiki/Add-Accessible-Shutdown-Restart-Button-Without-Requiring-Login-(%232041))
- [Issue #2005](https://github.com/CmMesquita/umbrel_fork/wiki/Ability-to-Add-a-Server-Shutdown-and-Restart-Schedule-to-the-Dashboard-(%232005))
- [Issue #1990](https://github.com/CmMesquita/umbrel_fork/wiki/Remove-Three-Widgets-Limit-(%231990))

### [Project Maintainability Status](https://github.com/CmMesquita/umbrel_fork/wiki/Project-Maintainability-Status)