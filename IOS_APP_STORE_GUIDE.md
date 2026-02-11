# Sunbeam Coffee - iOS App Store Submission Guide

## ✅ Capacitor iOS App Created!

Your Sunbeam Coffee app has been wrapped with Capacitor and is ready for iOS development.

### 📱 App Details
- **App Name**: Sunbeam Coffee
- **Bundle ID**: com.sunbeam.coffee
- **Platform**: iOS (Capacitor 5)

### 📂 Project Structure
```
sunbeam-coffee-app/
├── www/                    # Web assets
│   ├── index.html         # Homepage
│   ├── pick.html          # Pick Options
│   └── checkout.html      # Checkout
├── ios/                   # iOS native project
│   └── App/              # Xcode project
├── capacitor.config.json  # Capacitor configuration
└── package.json          # Node dependencies
```

### 🚀 Next Steps for App Store Submission

#### 1. **Install Xcode** (macOS Required)
You need a Mac with Xcode installed to build and submit to the App Store.
- Download Xcode from the Mac App Store
- Install Xcode Command Line Tools: `xcode-select --install`

#### 2. **Install CocoaPods** (on macOS)
```bash
sudo gem install cocoapods
cd "e:\Program Files\Antigravity\stitch\sunbeam-coffee-app"
cd ios/App
pod install
```

#### 3. **Open in Xcode** (on macOS)
```bash
npx cap open ios
```
This will open the project in Xcode.

#### 4. **Configure App in Xcode**
- Set your **Team** (Apple Developer account)
- Configure **Signing & Capabilities**
- Update **App Icons** (1024x1024 required)
- Set **Launch Screen**
- Configure **App Store Information**

#### 5. **Add App Icons**
Create app icons in these sizes and add to `ios/App/App/Assets.xcassets/AppIcon.appiconset/`:
- 1024x1024 (App Store)
- 180x180 (iPhone)
- 167x167 (iPad Pro)
- 152x152 (iPad)
- 120x120 (iPhone)
- 87x87 (iPhone)
- 80x80 (iPad)
- 76x76 (iPad)
- 60x60 (iPhone)
- 58x58 (iPhone)
- 40x40 (iPad)
- 29x29 (iPhone)
- 20x20 (iPad)

#### 6. **Build for App Store**
In Xcode:
1. Select **Any iOS Device** as the build target
2. Go to **Product > Archive**
3. Once archived, click **Distribute App**
4. Choose **App Store Connect**
5. Follow the submission wizard

#### 7. **App Store Connect**
1. Go to https://appstoreconnect.apple.com
2. Create a new app listing
3. Fill in app metadata:
   - App Name: Sunbeam Coffee
   - Subtitle: Premium South African Coffee
   - Description: (Use the description from README.md)
   - Keywords: coffee, south african, premium, e-commerce
   - Category: Food & Drink
4. Upload screenshots (iPhone 6.7" and 5.5" required)
5. Submit for review

### 🔄 Development Workflow

When you make changes to your web app:
```bash
cd "e:\Program Files\Antigravity\stitch\sunbeam-coffee-app"
npx cap sync ios
npx cap open ios
```

### 📝 Important Notes

- **Apple Developer Account Required**: $99/year
- **macOS Required**: iOS apps can only be built on macOS with Xcode
- **Testing**: Use Xcode Simulator or TestFlight for testing
- **Updates**: After App Store approval, you can push updates through App Store Connect

### 🎨 Branding Assets Needed

For a complete App Store submission, you'll need:
- [ ] App Icon (1024x1024 PNG)
- [ ] Launch Screen design
- [ ] App Store Screenshots (6.7" and 5.5" iPhone)
- [ ] App Preview video (optional but recommended)
- [ ] Privacy Policy URL
- [ ] Support URL

### 📱 Current Status

✅ Capacitor configured
✅ iOS platform added
✅ Web assets copied to www/
✅ Ready for Xcode development

⚠️ **Next**: Transfer this project to a Mac to continue with Xcode and App Store submission.

---

**Need Help?**
- Capacitor Docs: https://capacitorjs.com/docs/ios
- App Store Guidelines: https://developer.apple.com/app-store/review/guidelines/
- Xcode Help: https://developer.apple.com/xcode/
