# Drone Pre-Flight Checklist Website

A comprehensive, interactive web-based pre-flight checklist for drone pilots. This tool helps ensure safety and compliance by providing a structured checklist based on industry best practices.

## Features

🗂️ **Two Aircraft Types (tabs)**
- **Multirotor Drone**: the original checklist
- **Fixed Wing**: based on the X-UAV Talon (V-tail, pusher prop, hand/bungee launch, airspeed sensor, ArduPlane modes)
- Each tab keeps its own saved progress and exports its own report
- Link straight to a tab with `#multirotor` or `#fixed-wing`

✈️ **Multirotor Checklist**: 43 items organized across 9 categories
- Legal & Regulatory
- Weather Assessment
- Mechanical
- Sensors / IMU
- Systems / RC
- Electrical / Power
- Operational
- Safety & Comms
- Post-Flight

🛩️ **Fixed Wing Checklist**: 78 items across 12 categories, adding Airframe & Structure, Weight & Balance (CG), Control Surfaces (V-tail mixing and stabilisation direction), airspeed/pitot checks, Mission / Navigation and Launch

📋 **Flight Information Tracking**
- Drone model and serial number
- Pilot name and location
- Flight purpose and date
- Additional notes

✅ **Interactive Checklist**
- Check off items as you complete them
- Add notes for each item
- Real-time progress tracking
- Visual status indicators

📥 **Excel Export**
- Download comprehensive report with date/time
- Includes all drone and flight details
- Complete checklist status and notes
- Two worksheets: Summary and Detailed Checklist

💾 **Local Storage**
- Automatically saves progress
- Resume from where you left off
- No data sent to external servers

## How to Use

1. **Fill in Flight Details**
   - Enter drone model and serial number
   - Add pilot name, location, and flight purpose
   - Set the flight date (defaults to today)

2. **Complete the Checklist**
   - Go through each category
   - Check off items as you verify them
   - Add any relevant notes

3. **Download Report**
   - Click "Download Excel Report" button
   - File will be saved with timestamp
   - Contains all checklist data for record keeping

## Features in Detail

### Progress Tracking
- Visual progress bar showing completion percentage
- Real-time counter of completed items
- Category-by-category breakdown

### Quick Actions
- **Reset Checklist**: Clear all checkmarks to start fresh
- **Check All**: Quickly mark all items as checked
- **Download Excel Report**: Export results with all data

### Local Data Storage
All your input is automatically saved to your browser's local storage:
- Checklist status persists across sessions
- Notes are preserved
- Flight details are remembered

## Deployment to Netlify

### Method 1: Direct Upload
1. Go to [netlify.com](https://netlify.com)
2. Sign in or create an account
3. Drag and drop this `web-app` folder to deploy
4. Your site will be live immediately

### Method 2: Git Integration
1. Push this repository to GitHub
2. Connect your GitHub account to Netlify
3. Select the repository and deploy
4. Netlify will automatically update on each push

### Method 3: Netlify CLI
```bash
npm install -g netlify-cli
cd web-app
netlify deploy
```

## Files in This Directory

- `index.html` - Main application (self-contained with CSS and JavaScript)
- `README.md` - This file
- `netlify.toml` - Netlify configuration

## Browser Compatibility

Works in all modern browsers:
- Chrome/Chromium (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Data Privacy

✅ **100% Client-Side Processing**
- No data is sent to external servers
- No user tracking or analytics
- All processing happens in your browser
- Your checklist data is stored locally

## Customization

To modify the checklist items, edit the `multirotorChecklist` or `fixedWingChecklist` array in `index.html`:

```javascript
const fixedWingChecklist = [
    {
        category: "Your Category",
        items: [
            { name: "Item Name", detail: "Technical details..." },
            // Add more items
        ]
    }
];
```

## Support

For issues or suggestions, please refer to the original Excel file or contact your aviation authority for compliance requirements.

## License

This tool is provided for safety purposes. Always comply with local aviation regulations and manufacturer guidelines.

---

**Stay Safe. Fly Prepared.** ✈️
