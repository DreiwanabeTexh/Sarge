# 🗺️ Sarge GPS Tracker

A real-time GPS tracking web application with offline capabilities, designed for the Batangas region. Built with React, Vite, and Firebase, featuring interactive maps and LoRa wireless receiver integration.

## 📋 Overview

Sarge is a sophisticated GPS tracking system that captures real-time location data from LoRa wireless receivers, displays them on an interactive map, and maintains a complete location history. The application features robust offline support with map tile caching and data queuing for seamless operation even without internet connectivity.

## ✨ Key Features

### 🗺️ Mapping & Location Tracking
- **Interactive Leaflet Maps**: Real-time visualization with OpenStreetMap integration
- **15 Batangas Cities Supported**: Pre-configured locations across Batangas Province
- **Custom Markers**: Color-coded location pins with pulse animations
- **Location Filtering**: Filter and view history by municipality
- **Selected Location Popup**: Click markers to view full location details

### 📡 Data Collection & Transmission
- **LoRa Serial Integration**: Receive GPS coordinates via LoRa wireless protocol
- **Real-time Serial Feed**: Live display of incoming LoRa packet data with formatting
- **RSSI Signal Strength**: Monitor wireless signal quality (dBm)
- **Automatic Syncing**: Data automatically syncs to Firebase when available
- **Timestamp Tracking**: Every location includes precise timestamp

### 🔌 Offline Capabilities
- **Offline Map Caching**: Pre-cache map tiles for offline viewing
- **Tile Caching System**: 3×3 grid caching at zoom levels 10-14
- **Data Queue Management**: Queue locations while offline, sync when connected
- **Network Status Monitoring**: Real-time online/offline status detection
- **Local Persistence**: Browser storage for data and cache management

### 💾 Backend & Storage
- **Firebase Integration**:
  - Firestore for real-time data storage
  - Anonymous authentication
  - Cloud hosting
- **Address Caching**: Prevents repeated reverse geocoding requests
- **Offline Storage**: IndexedDB and localStorage for local data persistence

### 🎨 User Interface
- **Dark & Light Themes**: Toggle between interface modes
- **Mobile Responsive**: Fully optimized for mobile, tablet, and desktop
- **Audio/Visual Notifications**: Optional alerts for new location updates
- **Serial Terminal**: Formatted display of LoRa receiver data
- **Cache Statistics**: Monitor cache size, tile count, and coverage

## 🎯 Supported Locations

The application covers 15 municipalities across Batangas Province:

| Primary | Secondary | Tertiary |
|---------|-----------|----------|
| Batangas City (Default) | Lipa City | Balayan |
| Tanauan City | Taal | Calaca |
| Bauan | San Pascual | Nasugbu |
| Lobo | Taysan | Talisay |
| San Jose | Lemery | - |

**Default Center**: Batangas City (13.7565°N, 121.0583°E)

## 🛠️ Tech Stack

```
Frontend:
  • React 19.2.0 - UI framework
  • Vite 7.2.4 - Build tool & dev server
  • Tailwind CSS 4.1.17 - Styling
  • PostCSS 8.5.6 - CSS processing

Mapping:
  • Leaflet 1.9.4 - Interactive maps
  • React-Leaflet 5.0.0 - React bindings
  • OpenStreetMap - Tile provider

Backend:
  • Firebase 12.6.0 - Cloud services
  • Firestore - Real-time database
  • Firebase Authentication

UI Components:
  • Lucide React 0.554.0 - Icons
  • React Snowfall 2.4.0 - Seasonal effects

Build Tools:
  • ESLint 9.39.1 - Code linting
  • Autoprefixer 10.4.22 - CSS compatibility
```

## 🚀 Getting Started

### Prerequisites
- Node.js 16+ and npm
- Git
- Modern web browser with geolocation support

### Installation

1. **Clone the repository**:
```bash
git clone https://github.com/DreiwanabeTexh/Sarge.git
cd Sarge
```

2. **Install dependencies**:
```bash
cd gps-tracker
npm install
```

3. **Firebase Configuration**:
The Firebase config is already set up in `src/App.jsx` for the Sarge project (`sarge-4586f`). No additional setup needed.

### Development

**Start the development server**:
```bash
npm run dev
```

The app will be available at `http://localhost:5173` with hot module replacement enabled.

**Build for production**:
```bash
npm run build
```

**Preview production build**:
```bash
npm run preview
```

**Run linter**:
```bash
npm run lint
```

## 📖 Usage Guide

### Viewing the Map
1. Open the application in your browser
2. Grant location permission when prompted
3. The map centers on Batangas City by default
4. Use the location filter dropdown to navigate to other municipalities
5. Scroll to zoom in/out; drag to pan the map

### Caching Maps for Offline Use
1. Navigate to the map area you want to cache
2. Click the "Map Cache" button in the control panel
3. Select desired zoom levels (10-14 recommended)
4. Click "Pre-cache Area" - this downloads tiles for offline access
5. View cache statistics to monitor storage used

### Monitoring GPS Data
1. **Serial Feed**: Watch real-time LoRa packet data in the terminal
2. **Location History**: View all tracked locations with timestamps and RSSI signal strength
3. **Delete Records**: Use the trash icon to remove individual location logs
4. **Notifications**: Enable/disable audio alerts and visual notifications as needed

### Offline Operation
- The app automatically detects internet loss
- New locations are queued locally
- When connection returns, data automatically syncs to Firebase
- Offline status indicator shows cache coverage and active tiles

### Customization
- **Toggle Theme**: Use sun/moon icon to switch between dark and light modes
- **Sound Control**: Mute notifications while keeping visual alerts
- **Export Data**: Download location history as needed

## 📁 Project Structure

```
gps-tracker/
├── public/              # Static assets
│   └── index.html       # Main HTML template
├── src/
│   ├── App.jsx          # Main application component
│   ├── App.css          # Application styles
│   ├── index.css        # Global styles (Tailwind + custom fonts)
│   ├── main.jsx         # React entry point
│   └── assets/          # Logo and image files
├── build/               # Production build output
├── package.json         # Dependencies and scripts
├── vite.config.js       # Vite configuration
├── eslint.config.js     # ESLint rules
├── postcss.config.js    # PostCSS plugins
└── README.md            # This file
```

## 🔧 Key Components

### CustomTileLayer
Intelligent tile layer system that:
- Switches between online (OpenStreetMap) and offline (cached) tiles
- Displays cache status during offline operation
- Provides visual feedback for uncached areas
- Handles tile conversion to base64 for local storage

### OfflineTileCache
Background cache management component:
- Automatically caches visible tiles when online
- Prevents redundant caching
- Respects storage limits
- Updates cache metadata

### RecenterMap
Map view controller that:
- Centers map on selected locations
- Animates transitions smoothly
- Maintains zoom level consistency

### Serial Data Formatter
Parses and displays LoRa receiver data:
- Extracts latitude, longitude, timestamp, status, RSSI
- Color-codes different message types
- Shows connection status and data validity
- Formats output for easy readability

## 🌍 Firebase Integration

**Project**: sarge-4586f

**Services Used**:
- **Firestore**: Real-time document database for location logs
- **Authentication**: Anonymous sign-in for app access
- **Hosting**: Deployed at Firebase hosting

**Collections**:
- `locations`: GPS coordinates with timestamps and metadata
- `cache_metadata`: Map cache information

## 🔒 Privacy & Security

- Anonymous authentication (no user accounts required)
- All data stored in Firebase with security rules
- Local cache data remains on user's device
- No personal information collected beyond location data
- SSL/TLS encryption for all data transmission

## 🎓 Team

### Development Team
- Bool, Regina Annemarie I.
- De Castro, Aicert Reimiel E.
- Fanoga, Haidie N.
- Perez, Mhalik B.
- Santiago, Francis D.
- Talagtag, Karl Andrei C.

### Manuscript & Documentation
- Asilo, Sofhia Aubrey M.
- De Castro, Aldred Laurenze C.
- De Leon, Kate Hannah Bem P.
- Punzalan, Athena Ashley R.
- Salem, Jillian Ayesa T.

## 📝 License

This project is maintained by DreiwanabeTexh. For licensing details, contact the repository owner.

## 🐛 Troubleshooting

### Map Won't Load
- Check internet connection (or verify offline cache exists)
- Clear browser cache and localStorage
- Try zooming to a different area

### LoRa Data Not Appearing
- Verify LoRa receiver is connected and transmitting
- Check serial port permissions
- Review browser console for error messages

### Offline Map Tiles Not Showing
- Run the map pre-caching process again
- Check available storage space on device
- Verify you're in the areas that were cached

### Location History Empty
- Ensure Firebase project is properly configured
- Check browser's Storage permission
- Verify LoRa receiver is sending valid data

## 📞 Support

For issues, feature requests, or questions:
- Check the GitHub Issues page
- Review the troubleshooting section above
- Contact the development team

---

**Last Updated**: January 2026  
**Version**: 0.0.0  
**Status**: Active Development
