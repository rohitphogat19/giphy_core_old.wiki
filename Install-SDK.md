### Prerequisites
* Xcode 12.0 or Later
* An iOS or iPad device running iOS 11.0 or later.
* A valid [Channelize.io](https://channelize.io/) Account

### Integrate SDK

You can install LiveBroadcast SDK through CocoaPods. Please make sure you have installed CocoaPods on your Mac. See the installation guide
[Getting Started with CocoaPods](https://guides.cocoapods.org/using/getting-started.html#getting-started) 
or
[CocoaPods - HomeBrew](https://formulae.brew.sh/formula/cocoapods)

If you have already integrated CocoaPods in your project just add below pod to your podfile.

```ruby
pod 'LiveBroadcast'
```

For developers who had never used CocoaPods for an Xcode project, open a terminal window, move to your project directory, and then create a Podfile by running the below command:

``` ruby
pod init
```

Open the Podfile, delete all contents and paste following code. Replace `YourProjectName` with your target name of the project

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '11.0'

target 'YourProjectName' do
  use_frameworks!
  pod 'LiveBroadcast'
end
```

Now install the pods using the command:

```ruby
pod install --repo-update --verbose
```

### Add device permissions

Open your project `Info.plist` file and add following permission for your device

| Key | Type | Description |
| ----- | ----- | ----- |
| Privacy - Calendars Usage Description | String | The purpose for accessing the Calendar, for e.g to save broadcasts in Calendar |

### Use SDK in Project

Now use all classes and methods with the import statement.

```swift
import LiveBroadcast
```