# QA Bug Report Examples

Generic examples that work for any mobile app. No project-specific data included.

---

## Example 1: Button Not Responsive

### Input
```
Login button not working. Tap it and nothing happens. 
iPhone 12, iOS 16.2, v2.1
```

### Output
```markdown
**Bug Report: Login button not responding to tap on authentication screen**

**Environment Details**

* Environment: Production
* Device and OS: iPhone 12, iOS 16.2
* App version: v2.1
* Reproducibility rate (x/y): 1/1

**Step to Reproduce**

1. Launch the application
2. Navigate to the login screen
3. Tap the login button
4. Observe the result

**Expected Result**

* Login button should respond to tap gesture
* Action should be triggered (navigation, API call, etc.)
* User should see loading state or next screen

**Actual Result**

* Login button does not respond to tap
* No action is triggered
* No feedback or state change occurs

**Evident (screenshots, videos, text)**

[Screenshots/video showing unresponsive button to be attached]
```

---

## Example 2: Content Overlap After Rotation

### Input
```
After rotating phone to landscape, content gets cut off.
Samsung Galaxy S21, Android 12, v3.0. Tested 3 times, always happens.
```

### Output
```markdown
**Bug Report: Screen content cut off when rotating device to landscape orientation**

**Environment Details**

* Environment: Production
* Device and OS: Samsung Galaxy S21, Android 12
* App version: v3.0
* Reproducibility rate (x/y): 3/3

**Step to Reproduce**

1. Launch the application
2. Navigate to main content screen
3. Rotate device to landscape orientation
4. Observe the content layout

**Expected Result**

* Content should properly adapt to landscape orientation
* All UI elements should be visible and accessible
* Layout should respond to orientation change
* No content should be clipped or hidden

**Actual Result**

* Content is cut off at the edges in landscape mode
* Some UI elements are partially or fully hidden
* Layout does not properly adapt to landscape
* Content is visible and displays correctly in portrait mode

**Evident (screenshots, videos, text)**

[Screenshots showing landscape cutoff and portrait working correctly]
```

---

## Example 3: Form Field State Not Saved

### Input
```
Fill out form, go back, come back - all fields are empty.
Expected: fields should remember my input.
iPhone 13 Pro, iOS 17.1, v2.5. Happens every time I test.
```

### Output
```markdown
**Bug Report: Form input not persisted when navigating away and returning**

**Environment Details**

* Environment: Production
* Device and OS: iPhone 13 Pro, iOS 17.1
* App version: v2.5
* Reproducibility rate (x/y): 5/5

**Step to Reproduce**

1. Navigate to the form screen
2. Fill in multiple form fields with data
3. Navigate away from the form screen
4. Navigate back to the form
5. Observe the form fields

**Expected Result**

* Form fields should retain previously entered data
* All input should be preserved during navigation
* Form state should persist until explicitly cleared

**Actual Result**

* Form fields are empty after returning to the screen
* All previously entered data is lost
* Form resets to default/empty state

**Evident (screenshots, videos, text)**

[Screenshots showing filled form, navigation, and empty form after return]

**Additional Notes**

* Issue is reproducible 100% of the time
* Related to form state management during navigation
```

---

## Example 4: API Call Timeout

### Input
```
When I submit, loading spinner shows forever. No error message.
Tested on wifi and cellular.
Pixel 6, Android 13, v1.8. Started after v1.7 update (regression).
```

### Output
```markdown
**Bug Report: API submission timeout without error feedback on form submit**

**Environment Details**

* Environment: Production
* Device and OS: Google Pixel 6, Android 13
* App version: v1.8
* Reproducibility rate (x/y): 5/5

**Step to Reproduce**

1. Navigate to the submission form
2. Fill in required form fields
3. Tap the submit button
4. Observe loading state and result

**Expected Result**

* Loading spinner should display during API request
* Request should complete within reasonable time (e.g., 30 seconds)
* Success or error message should be displayed
* Form should proceed or show appropriate error state

**Actual Result**

* Loading spinner appears and continues indefinitely
* No timeout occurs or error is displayed
* No feedback is given to user
* Form becomes stuck in loading state
* User cannot retry or cancel operation

**Evident (screenshots, videos, text)**

[Video showing infinite loading spinner, screenshots of stuck state]

**Additional Notes**

* Issue occurs on both WiFi and cellular networks
* This is a regression - issue was not present in v1.7
* Problem appeared after update to v1.8
* Related to API timeout handling and error feedback
```

---

## Example 5: Dropdown Menu Not Opening

### Input
```
Tap dropdown menu, nothing happens. Menu should show options.
iPhone 11, iOS 15.8, v2.0. First time seeing this.
```

### Output
```markdown
**Bug Report: Dropdown menu not opening when tapped on settings screen**

**Environment Details**

* Environment: Production
* Device and OS: iPhone 11, iOS 15.8
* App version: v2.0
* Reproducibility rate (x/y): 1/1

**Step to Reproduce**

1. Navigate to the settings screen
2. Locate the dropdown menu
3. Tap on the dropdown menu
4. Observe the result

**Expected Result**

* Dropdown menu should expand/open
* List of menu options should be displayed
* User should be able to select an option

**Actual Result**

* Dropdown menu does not respond to tap
* Menu remains closed
* Options are not displayed
* No visual feedback is provided

**Evident (screenshots, videos, text)**

[Screenshots showing closed dropdown and expected menu options]
```

---

## Example 6: Text Too Small on Phone

### Input
```
Text is hard to read on small screen. Looks fine on tablet.
Samsung Galaxy A12, Android 11, v1.9. iPhone SE, iOS 15, v1.9.
Device screen sizes too small.
```

### Output
```markdown
**Bug Report: Text size not optimized for small device screens**

**Environment Details**

* Environment: Production
* Device and OS: Samsung Galaxy A12, Android 11 and iPhone SE, iOS 15
* App version: v1.9
* Reproducibility rate (x/y): 2/2

**Step to Reproduce**

1. Launch app on small-screen device (e.g., iPhone SE, Galaxy A12)
2. Navigate to main content screen
3. View the displayed text
4. Observe readability and size

**Expected Result**

* Text should be readable and appropriately sized
* Font size should scale properly for small screens
* Text should not require zooming to read
* All content should be visible without scrolling excessively

**Actual Result**

* Text is too small to read comfortably on small screens
* Readability is compromised
* User must zoom in to read content
* Text displays correctly on larger devices (tablets)

**Evident (screenshots, videos, text)**

[Screenshots from iPhone SE and Galaxy A12 showing small text, comparison with tablet version]

**Additional Notes**

* Issue affects small-screen devices specifically
* Problem does not occur on tablet-sized devices
* Related to responsive font sizing and screen size adaptation
```

---

## Example 7: Image Not Loading

### Input
```
Profile picture doesn't load on first app open. 
If I force close and reopen, it shows.
Tested: iPhone 14, iOS 17, v3.1
Tested: Pixel 7, Android 14, v3.1
Both devices same issue.
```

### Output
```markdown
**Bug Report: User profile image not loading on first app launch**

**Environment Details**

* Environment: Production
* Device and OS: iPhone 14, iOS 17 and Pixel 7, Android 14
* App version: v3.1
* Reproducibility rate (x/y): 2/2

**Step to Reproduce**

1. Force close the application completely
2. Launch app fresh
3. Navigate to user profile screen
4. Observe if profile image loads

**Expected Result**

* Profile image should load immediately on first app launch
* Image should display within reasonable time
* Image should persist while app is running

**Actual Result**

* Profile image does not load on first app launch
* Image placeholder or blank space is shown
* Image loads only after force closing and reopening app
* Image is cached/displayed correctly on subsequent launches

**Evident (screenshots, videos, text)**

[Screenshots showing blank profile image on first launch, loaded image after app restart]

**Additional Notes**

* Issue occurs on both iOS and Android platforms
* Affects multiple devices with different OS versions
* Related to image caching or loading logic on app initialization
* Workaround: Force close and reopen app
```

---

## Example 8: Search Not Filtering Results

### Input
```
Type in search box, results don't filter. Just shows all items.
Expected: should filter as I type.
Staging environment testing.
Device: Samsung S22, Android 13, v2.3 (staging)
```

### Output
```markdown
**Bug Report: Search input not filtering results in staging environment**

**Environment Details**

* Environment: Staging
* Device and OS: Samsung Galaxy S22, Android 13
* App version: v2.3
* Reproducibility rate (x/y): 1/1

**Step to Reproduce**

1. Navigate to the search/list screen
2. Tap on the search input field
3. Type keywords or search terms
4. Observe the displayed results

**Expected Result**

* Results should filter dynamically as text is typed
* Only matching items should be displayed
* Unmatched items should be hidden
* Search should be case-insensitive and match partial strings

**Actual Result**

* Search input accepts text but does not filter results
* All items continue to display regardless of input
* No filtering occurs
* Search functionality is non-functional

**Evident (screenshots, videos, text)**

[Screenshots showing search box with text and unfiltered full list of results]

**Additional Notes**

* Testing in Staging environment
* Issue prevents search functionality from working
* Related to search filter implementation
```

---

## Key Patterns in These Examples

✅ **No project-specific data** - Generic app features  
✅ **Multiple platforms** - iOS and Android examples  
✅ **Various issue types** - UI, state, API, rendering  
✅ **Clear input/output** - Shows before/after  
✅ **Realistic scenarios** - Common mobile app bugs  

## How to Use These Examples

1. **Copy the input** from any example
2. **Paste into Claude** with the skill
3. **See the output** format
4. **Apply to your own bugs** using similar structure

---

**These examples work for any mobile app - customize as needed for your specific project.**
