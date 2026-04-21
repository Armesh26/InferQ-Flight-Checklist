# Quick Start Guide

## Running Locally

### Option 1: Python (Recommended - No Installation Needed)
```bash
cd web-app
python -m http.server 8000
```
Then open: http://localhost:8000

### Option 2: Node.js with http-server
```bash
npm install -g http-server
cd web-app
http-server
```

### Option 3: Live Server (VS Code Extension)
1. Install "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

### Option 4: Simple File Open
- Just open `index.html` directly in your browser
  - Most features work, but some browsers may have restrictions on local file storage

## Testing the Application

1. **Fill in Sample Data**
   - Enter a drone model: "DJI Air 3"
   - Enter serial number: "12345ABC"
   - Fill in other flight details

2. **Test Checklist**
   - Check off a few items
   - Add some notes
   - Verify progress bar updates
   - Refresh page to verify data persists (it should!)

3. **Test Export**
   - Click "Download Excel Report"
   - Verify Excel file downloads with timestamp
   - Open it to verify all data is present

## Browser Developer Tools

To check local storage:
1. Press F12 to open Developer Tools
2. Go to "Application" or "Storage" tab
3. Look for "Local Storage" 
4. You'll see "flightChecklist" stored as JSON

## Troubleshooting

### Data not saving?
- Make sure you're running on a local server (not file://)
- Check browser's local storage settings
- Try a different browser

### Excel not downloading?
- Check if pop-ups are blocked
- Check browser download settings
- Try a different browser

### Styling looks wrong?
- Hard refresh the page (Ctrl+Shift+R or Cmd+Shift+R)
- Clear browser cache
- Try a different browser

## Before Deployment

1. Test all features locally
2. Test on mobile devices
3. Verify Excel export works correctly
4. Check that local storage persists across sessions

## Deployment Checklist

- [ ] All features tested locally
- [ ] Mobile responsiveness verified
- [ ] Excel export tested
- [ ] Data persistence working
- [ ] Ready for Netlify deployment
