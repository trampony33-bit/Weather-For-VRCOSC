# Weather-For-VRCOSC
A lightweight, privacy-focused Python GUI program that securely broadcasts your local temperature and regional National Weather Service (NWS) alerts directly to your VRChat Chatbox via OSC—without exposing your specific city or location data to other players.

# VRChat Anonymous Weather & Alerts OSC

A clean, lightweight Windows GUI application that securely streams your local temperature and active National Weather Service (NWS) warnings straight into your VRChat chatbox using OSC (Open Sound Control).

Designed from the ground up for **absolute privacy**, this tool allows you to show off your local climate and track severe weather threats in real-time without revealing your specific coordinates, city, or location to other players in the instance.

## ✨ Features

- **Bulletproof Privacy:** Your private inputs (City, State, Zip) are processed locally. Only broad, anonymized regional data (e.g., `[GA ALERT] Tornado Watch`) and raw numerical temperatures are broadcasted to VRChat.
- **Dynamic Local Temperature:** Automatically pulls current temperature conditions using your localized data through a free, keyless API.
- **Real-Time NWS Tracking:** Monitors official National Weather Service streams every 5 minutes for extreme or severe conditions.
- **Immersive In-Game Chimes:** Seamlessly triggers VRChat's native notification sound parameter *only* when a brand-new weather hazard or severe warning is actively declared.
- **Threaded GUI Engine:** Built with a background network worker thread to ensure the application window never locks up or displays "Not Responding" while fetching active data streams.

## 🛠️ Installation & Setup

### Prerequisites
To run the source script directly, you will need **Python 3.x** installed on your machine along with these network dependencies:

```bash
pip install requests python-osc
