Humbug allows you to bulk rename image files based on barcodes that are contained within the image. This may be useful if you are digitizing old documents or plant specimen. Simply place a barcode with an identifier next to the item you want to digitize and take a photo of it. Humbug will then rename the images based on the barcode for you.

# Main procedure

[[images/humbug-menu-image-renamer.png]]

To start the process, select `File` `>` `Bulk image renaming`. A new dialog will open. Select the folder containing your images as the **Source** and optionally select a **Target** location (if not specified, this will be Source/renamed). Hit **OK** to start the renaming process. A progress bar will appear indicating how many images have been processes already. When finished, Humbug will show a dialog listing the images that don't contain a barcode and therefore couldn't be renamed.

# Advanced options

[[images/humbug-image-renamer-dialog-folders.png]]
[[images/humbug-image-renamer-dialog-options.png]]

Humbug allows you to specify what should happen if any of the two following cases occurs:

 - **On missing barcode**: What to do if no barcode is found in an image?
   - **Skip image**: The image is skipped and will be missing from the output.
   - **Copy original**: The image will be copied to the target folder with its original filename.
 - **On multiple barcodes**: What to do if more than one barcode is found in the image?
   - **Concatenate barcodes**: Concatenates (joins/chains) all barcodes together separated by "-" symbols.
   - **Pick first barcode**: Picks the first found barcode.
 - **Restrict to barcode type**: Humbug will only look for barcodes of the given type in the images and ignore all other barcodes.
 - **'Try harder' mode**: Optimizes the scanning process for accuracy, but will slow it down.

Note that Humbug cannot guarantee any specific order of barcodes if multiple barcodes are found in an image.