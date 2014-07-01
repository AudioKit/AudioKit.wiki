Documentation Instructions
==========================

We use appledoc to create Apple-style documentation and Quick Help from within Xcode.

http://gentlebytes.com/appledoc/

Follow their instruction to install, which was basically to:
* Clone the repository
* Open Xcode Project, built target
* Either run the script or manually copy the executable and template files
* Test with appledoc --help

After installation, use this command from within the AudioKit Xcode folder to run documentation generator.

    appledoc --project-name "AudioKit" \
    --project-company "Hear For Yourself" \
    --company-id com.hearforyourself \
    --no-repeat-first-par \
    --output ~/help \
    .

Documentation will be automatically reloaded in Xcode, but Quick Help will not be updated until you manually restart Xcode.

Since appledoc uses file comments to generate the documentation, engaging in good, consistent commenting habits is essential.   Appledoc makes the method signature's variable names relevant.  Instead of having short names here we should actually have the most evocative names possible because they will appear in the documentation and Quick Help.  In general, the implementation variables can be the short ones.