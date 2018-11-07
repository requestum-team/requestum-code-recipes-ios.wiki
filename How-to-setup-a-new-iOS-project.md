1. Create a new project in Xcode <br>
```
Template: Single View App
Product Name: Name of the app starts from capital letter without spaces. Example: HelloWorld
Team: Alex Djimiev
Organization Name: Requestum
Organization Identifier: com.requestum
Language: Swift
Leave checkboxes empty for Use Core Data, Include Unit Tests, Include UI Tests
```
It is preferred to set production client's organization and bundle id initially. If not, it will be needed to move later.

2. A project should be inside the repository root folder without extra folders
```
repository-folder/HelloWorld.xcodeproj - correct
repository-folder/HelloWorld/HelloWorld.xcodeproj - wrong
```

3. Remove created by `default ViewController`

4. Mark scheme as `Shared` in `Manage Schemes`

5. Set minimum iOS target to the previous major version (if iOS 11 is the latest, then iOS 10.0)

6. Add `.gitignore` file in the root folder, use https://github.com/github/gitignore to find appropriate files for the used programming language and computer OS (combine in one file)

7. Add `Cocoapods`, libraries included by default for a client-server app is below. `Pods folder should be included in .gitignore` 
```
Podfile

platform :ios, '10.0'

target 'HelloWorld' do
  
  use_frameworks!
  inhibit_all_warnings!

  pod 'Alamofire', '~> 4.7'
  pod 'ObjectMapper', '~> 3.3'
  pod 'SDWebImage', '~> 4.4'
  pod 'IQKeyboardManagerSwift', '~> 6.0'
  pod 'R.swift', '~> 4.0'
  pod 'SwiftLint'
  pod 'Fabric'
  pod 'Crashlytics'
  pod 'JGProgressHUD', '~> 2.0'
  pod 'AlamofireNetworkActivityIndicator', '~> 2.2'
  pod 'HTTPStatusCodes', '~> 3.2'
  
end
```

8. Add `SwiftLint` https://github.com/requestum-team/requestum-code-recipes-ios/tree/master/SwiftLint

9. Add `R.swift` https://github.com/mac-cain13/R.swift

10. Add `Fabric` with `Crashlytics` via Cocoapods, create an app in `Requestum Fabric Organization`

11. Add needed `Basic classes` from  https://github.com/requestum-team/requestum-code-recipes-ios <br>
Call `App.setup()` in AppDelegate didFinishLaunching <br>
Add Resources/Localization/Alerts.string for AlertsManager and follow strings Localization in the same style

12. `Run` app, make sure everything is ok

13. Setup `Fastlane` for beta / prod build and upload on Crashlytics, and for snapshots to test UI