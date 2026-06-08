# Ammonia Freshness Detector

A visually appealing mobile application for analyzing food freshness through RGB color detection. This app uses ammonia level analysis to determine if food is fresh, nearly spoiled, or spoiled.

## ✨ Features

### 📸 Image Capture & Analysis
- Camera integration for iOS and Android
- Real-time RGB color extraction
- Ammonia level calculation based on RGB values
- Instant freshness status determination

### 📊 Analytics & History
- Complete analysis history with timestamps
- Interactive line charts showing ammonia trends
- RGB value recording and tracking
- Refresh and view historical data

### 📁 Data Export
- Export all analysis results to Excel (.xlsx)
- Includes timestamps, ammonia levels, confidence scores
- Easy sharing via email or cloud storage

### 🎨 User Interface
- Beautiful, intuitive design
- Status indicators (Fresh, Nearly Spoiled, Spoiled)
- Color-coded results (Green, Amber, Red)
- Dark-themed navigation
- Responsive layout for all screen sizes

### ⚙️ Settings & Configuration
- Notification preferences
- Dark mode support
- Calibration guide
- Privacy settings
- Data management options

## 📊 Freshness Status Levels

### ✓ Fresh (Green)
- **Green RGB Value:** 225-145
- **Ammonia Level:** 0-30%
- **Status:** Safe to consume

### ⚠ Nearly Spoiled (Amber)
- **Green RGB Value:** 144-91
- **Ammonia Level:** 30-70%
- **Status:** Use with caution

### ✗ Spoiled (Red)
- **Green RGB Value:** Below 90
- **Ammonia Level:** 70-100%
- **Status:** Do not consume

## 🚀 Installation

### Prerequisites
- Node.js 14 or higher
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)

### Setup

\`\`\`bash
# Clone the repository
git clone https://github.com/44205-ship-it/ammonia-freshness-detector.git
cd ammonia-freshness-detector

# Install dependencies
npm install

# Start the app
npm start

# For iOS
npm run ios

# For Android
npm run android
\`\`\`

## 📁 Project Structure

\`\`\`
├── App.tsx                 # Main app component with navigation
├── app.json                # Expo configuration
├── package.json            # Dependencies and scripts
├── tsconfig.json           # TypeScript configuration
├── .gitignore              # Git ignore rules
├── src/
│   ├── screens/
│   │   ├── CameraScreen.tsx      # Camera capture interface
│   │   ├── ResultsScreen.tsx     # Analysis results display
│   │   ├── HistoryScreen.tsx     # History and analytics
│   │   └── SettingsScreen.tsx    # App settings
│   └── utils/
│       ├── colorAnalysis.ts      # RGB analysis logic
│       ├── permissions.ts        # Permission management
│       ├── storage.ts            # Local data storage
│       └── excelExport.ts        # Excel export functionality
└── README.md               # This file
\`\`\`

## 📦 Dependencies

### Core
- \`react-native\` - Mobile framework
- \`expo\` - React Native development environment
- \`react-navigation\` - Navigation library

### Camera & Media
- \`expo-camera\` - Camera access
- \`expo-media-library\` - Photo gallery access
- \`expo-sharing\` - File sharing

### Data & UI
- \`react-native-chart-kit\` - Charts and graphs
- \`xlsx\` - Excel file generation
- \`moment\` - Date/time formatting

## 🎯 Usage

### 1. Capture Analysis
1. Open the **Capture** tab
2. Point the camera at your test strip or food
3. Position the target in the center circle
4. Tap the capture button
5. View instant results

### 2. View History
1. Go to the **History** tab
2. View all past analyses with timestamps
3. Switch between list and chart view
4. Delete individual records or clear all data

### 3. Export Data
1. In **History** tab, tap **Export Excel**
2. Select share destination
3. Excel file with all data is created and shared

### 4. Settings
1. Navigate to **Settings** tab
2. Configure notifications and appearance
3. View calibration and freshness level guides
4. Manage privacy and data

## 🔬 Technical Details

### RGB Analysis Algorithm

The app uses a proprietary algorithm that analyzes the green channel intensity:

- **Input:** RGB values extracted from camera image
- **Processing:** Green channel value is the primary indicator
- **Output:** Ammonia level (0-100%) and freshness status

### Data Storage
- Local storage using AsyncStorage
- Maximum 1000 records stored
- Auto-purge of oldest records when limit exceeded

### Excel Export
- Uses XLSX library for spreadsheet generation
- Includes: Timestamp, Status, Ammonia Level, Confidence, RGB values, Description
- Can be opened in Excel, Google Sheets, or any spreadsheet app

## 📱 Platform Support

- ✅ iOS 12+
- ✅ Android 5+
- 📱 Responsive design for all screen sizes
- 🌐 Portrait and landscape orientations

## 🔐 Permissions Required

### iOS
- Camera access
- Photo library read/write

### Android
- Camera
- Read external storage
- Write external storage

## 💡 Best Practices

1. **Calibration:** Use known fresh food items to calibrate RGB values
2. **Lighting:** Ensure consistent lighting conditions for accurate readings
3. **Positioning:** Keep food centered in the target circle
4. **Multiple Samples:** Take multiple readings for better accuracy
5. **Regular Updates:** Keep the app updated for best performance

## 🔧 Troubleshooting

### Camera Not Working
- Ensure camera permissions are granted
- Restart the app
- Check device camera functionality

### Export Issues
- Ensure sufficient storage space
- Grant file sharing permissions
- Try exporting smaller batches of data

### Inaccurate Results
- Verify lighting conditions
- Ensure proper camera positioning
- Calibrate with known fresh items

## 🚀 Future Enhancements

- 🔄 Real-time video analysis
- 🤖 Machine learning for improved accuracy
- 📈 Advanced analytics dashboard
- ☁️ Cloud data backup
- 🔔 Smart notifications
- 🌍 Multi-language support

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Submit a pull request

## 📄 License

MIT License - See LICENSE file for details

## 💬 Support

For issues, questions, or suggestions:
- Email: support@example.com
- GitHub Issues: [Report Issue](https://github.com/44205-ship-it/ammonia-freshness-detector/issues)

## 📝 Version History

### v1.0.0 (Current)
- Initial release
- Camera capture with RGB analysis
- History and analytics
- Excel export functionality
- Settings and calibration guide

---

**Made with ❤️ for food safety**
