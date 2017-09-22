1) Open project “General” setting, click the “+” on framework and libraries and select the memory.dylib

2) Open project “Build Phases” setting, click on “Copy Bundle Resources”, and select memory.dylib under Framework.

3) Click the “+” button in the upper left hand corner. Select “New Run Script Phases”.

4) Open the new “Run Scripts” section. Under the “Shell” textbox, in the text area, insert:

    MYLIBNAME=memory.dylib
    install_name_tool -change /usr/local/lib/$MYLIBNAME @executable_path/../Resources/$MYLIBNAME  
    "$BUILT_PRODUCTS_DIR/$EXECUTABLE_PATH"

5) In one of the header files (probably ViewController.h), import the memory.h file. The memory-dylib folder will need to be present outside of this folder.

    #import "../../../memory-dylib/memory/memory.h"