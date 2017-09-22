To elevate an applications privileges to administrative levels, you need to create the SecTaskAccess key in your info.plist file.

Add this to your info.plist file with a text editor.

    <key>SecTaskAccess</key>
    <array>
        <string>allowed</string>
        <string>debug</string>
    </array>