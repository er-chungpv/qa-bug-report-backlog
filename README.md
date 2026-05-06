# QA Bug Report Generator for Backlog

A professional Claude skill that converts informal bug descriptions into standardized, structured bug reports for mobile applications (iOS and Android).

## 🎯 What It Does

Transforms messy bug descriptions into professional reports automatically:

```
Input: "The navigation bar overlaps content on Android. Device: Samsung S21, Android 12, v5.20"
Output: Professional structured bug report with all required fields
```

**No clarifying questions. No back-and-forth. Just clean reports.**

## ✨ Key Features

- ✅ **Professional Format** - Consistent, standardized structure
- ✅ **Zero Questions** - Intelligently infers missing information
- ✅ **Multi-language** - Handles English, Vietnamese, Japanese mixed inputs
- ✅ **Smart Defaults** - Fills gaps with reasonable assumptions
- ✅ **Markdown Output** - Ready to copy-paste into issue trackers

## 📦 Installation

### Claude Desktop
1. Download the `qa-bug-report-backlog` folder
2. Copy to your Claude skills directory
3. Restart Claude

### Claude.ai Projects
1. Copy content from `skills/bug-report/SKILL.md`
2. Paste into your project instructions
3. Start using

## 🚀 Quick Start

### Step 1: Paste a bug description

```
User profile picture doesn't load on app startup.
Force close and reopen - then it shows up.
Tested on iPhone 14 iOS 17 and Pixel 7 Android 14, both v2.5
Happens every time.
```

### Step 2: Get a professional report

```markdown
**Bug Report: User profile image not loading on initial app launch**

**Environment Details**

* Environment: Production
* Device and OS: iPhone 14, iOS 17 and Pixel 7, Android 14
* App version: v2.5
* Reproducibility rate (x/y): 2/2

**Step to Reproduce**

1. Force close the application completely
2. Launch the application fresh
3. Navigate to user profile screen
4. Observe if profile image displays

**Expected Result**

* User profile image should load immediately on app launch
* Image should display within reasonable time
* Image should remain visible during the session

**Actual Result**

* Profile image fails to load on first app launch
* Placeholder or blank space is shown instead
* Image loads correctly only after force closing and relaunching app
* Image displays properly on subsequent app launches

**Evident (screenshots, videos, text)**

[Screenshots showing blank profile on first launch, loaded image after restart]

**Additional Notes**

* Issue affects both iOS and Android platforms
* Consistent across different devices with varying OS versions
* Likely related to image cache initialization on app startup
* Workaround: Force close and reopen application
```

## 📋 Report Structure

Every generated report includes:

1. **Bug Title** - Clear, descriptive, sentence case
2. **Environment Details** - Environment, Device/OS, App version, Reproducibility rate
3. **Steps to Reproduce** - Numbered, actionable steps
4. **Expected Result** - What should happen
5. **Actual Result** - What actually happens
6. **Evidence** - Screenshots, videos, attachments
7. **Additional Notes** - Context, regression info (optional)

## 🎓 Examples

See `skills/bug-report/assets/bug-report-examples.md` for:
- Simple bugs
- Complex platform-specific issues
- State management bugs
- UI rendering issues
- And more...

## 🔧 How It Works

The skill processes your input by:

1. **Extracting** key details (device, version, steps, environment)
2. **Organizing** into the standard format
3. **Inferring** missing information intelligently
4. **Validating** against quality checklist
5. **Outputting** as clean markdown

### Smart Inference Examples

| You Write | Skill Infers |
|-----------|-------------|
| "Happens every time" | Reproducibility: 5/5 |
| "iOS 17, iPhone 14" | Environment: Production |
| No device mentioned | Device: Not specified |
| "Also happened in v5.16" | Regression tracked |

## 💡 Usage Tips

1. **Be specific about screens** - Include T3-1, T4-1 format if available
2. **Mention version numbers** - Helps identify regressions
3. **Include device models** - Not just "iPhone" but "iPhone 14"
4. **Mix languages freely** - Vietnamese/English both work
5. **Describe steps clearly** - What you did and what you observed

## 📱 Supported Platforms

### iOS
- iPhone X, XS, XR, 11, 12, 13, 14, 15+
- iPad Air, iPad Pro
- iOS 14.x - 18.x

### Android
- Samsung Galaxy, Google Pixel, OnePlus, etc.
- Android 10 - 15+

## 🎯 Best For

- QA engineers writing bug reports
- Test automation specialists
- Mobile development teams
- Anyone who needs consistent bug documentation
- Teams using Jira, Linear, GitHub Issues, or similar

## 📖 More Info

- **Skill definition:** See `skills/bug-report/SKILL.md`
- **Bug report template:** See `skills/bug-report/assets/bug-template.md`
- **Examples:** Check `skills/bug-report/assets/bug-report-examples.md`
- **Contributing:** See `CONTRIBUTING.md`
- **License:** MIT (see LICENSE file)

## ⚡ Time Saved

**Before:** 5-10 minutes per bug report (writing + formatting)  
**After:** 30 seconds per bug report (paste + copy output)

---

**Made for teams that value consistency and speed.**

*Convert messy bug descriptions into professional reports in seconds.*
