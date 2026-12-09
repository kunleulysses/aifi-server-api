# ⚙️ AI-Fi :: Server API (The Communications Hub)

## 🌌 Overview
The **Server API** is the routing gateway of the AI-Fi organism. It handles all intra-cluster communication and provides the data endpoints used by the Web Client.

## 🧠 Role & Responsibility
- **Data Routing**: Facilitates requests between the Web Client and the Persistence Layer.
- **Access Control**: Validates authentication tokens for cluster-wide service access.
- **Backend Service**: Provides a unified API layer for triggering worker tasks.

## 📂 File Manifest
- `package.json`: Contains backend dependencies for the API service.
- `snap/`: (System-level) Core runtime snaps for the Ubuntu environment.

## 🚀 Restoration Deep Dive
1. **Provision**: Ubuntu 22.04 instance.
2. **Setup**: `npm install` your API framework dependencies.
3. **Environment**: Ensure the API has the database credentials and endpoint IPs configured.
4. **Daemonization**: Run as a managed service via PM2 or systemd.
