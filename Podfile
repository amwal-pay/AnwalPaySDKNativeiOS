platform :ios, '15.0' # Recommended minimum iOS version



target 'AnwalPaySDKNativeiOSExample' do
  use_frameworks! # Required for Flutter modules

  # Use Debug for simulator testing, Release for device/production
  # CocoaPods Trunk is read-only since 2026-12-02 and stops at 1.1.114, so newer
  # amwalsdk versions come from the podspec on their GitHub release.
#   pod 'amwalsdk/Debug', :podspec => 'https://github.com/amwal-pay/AnwalPaySDKNativeiOSExample/releases/download/v1.1.125/amwalsdk.podspec'
  pod 'amwalsdk/Release', :podspec => 'https://github.com/amwal-pay/AnwalPaySDKNativeiOSExample/releases/download/v1.1.125/amwalsdk.podspec'
#   pod 'amwalsdk/Release', :path => '../amwal_pay_sdk/AnwalPaySDKNativeiOSExample/amwalsdk'
end

# FlutterPluginRegistrant is a static xcframework. CocoaPods with use_frameworks!
# links it into both amwalsdk.framework (correct) and the main app binary (duplicate).
# This hook removes it from the main app's linker flags so GeneratedPluginRegistrant
# is only defined once — inside amwalsdk.framework where AmwalSDK.swift calls it.
post_install do |installer|
  # The amwalsdk podspec declares iOS 13.0, and Xcode 27 rejects deployment
  # targets below 15.0 ("supported ... is 15.0 to 27.2.x"). Raise every pod
  # target to the app's minimum.
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      if Gem::Version.new(config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] || '0') < Gem::Version.new('15.0')
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
      end
    end
  end

  # FlutterPluginRegistrant is a static lib already linked into amwalsdk.framework.
  # Removing it from the main app's ldflags prevents the duplicate GeneratedPluginRegistrant class.
  support_files = File.join(installer.sandbox.root.to_s, 'Target Support Files', 'Pods-AnwalPaySDKNativeiOSExample')
  Dir.glob(File.join(support_files, '*.xcconfig')).each do |path|
    content = File.read(path)
    updated = content.gsub('-framework "FlutterPluginRegistrant"', '')
    File.write(path, updated) if updated != content
    puts "post_install: patched #{File.basename(path)}" if updated != content
  end
end
