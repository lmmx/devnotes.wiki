- Install new languages via `apt` as `tesseract-ocr-{lang}` where `{lang}` is the language code or `all`
  - Oddly, `grc` (Ancient Greek) doesn't exist here, but `ell` is Modern Greek. It doesn't seem to be in `all` either (see the dependency list with `apt show`)
  - run as `tesseract input.png out -l eng+ell` etc.
- After installing, use `pip install pytesseract` and set `lang` to the `-l` string as a parameter

There are multiple interfacing functions to pytesseract:

- `pytesseract.image_to_boxes`
  - the bounding boxes are for entire words
- `pytesseract.image_to_data`
  - these are per-letter bounding boxes
- `pytesseract.image_to_osd`
  - OSD stands for 'orientation and script' detection
  - see [Combined Script and Page Orientation Estimation using the Tesseract OCR engine](https://tesseract-ocr.github.io/docs/Combined_Orientation_and_Script_Detection_using_the_Tesseract_OCR_Engine.pdf)
- `pytesseract.image_to_string`
  - this is the transcribed string, i.e. conjoined OCR-detected characters, with spaces

The `image_to_osd` function fails for me as the `apt`-packaged version is 4.0.0, and there is a [documented](https://github.com/tesseract-ocr/tesseract/issues/1702) bug which raises an error for the wrapper and prevents the OSD function from returning.

- The issue was resolved in version 4.1.1 (commit [a209a6...](https://github.com/tesseract-ocr/tesseract/commit/a209a6b4b503c6ada4ce6eb257fde2b76c47f771) took place on 20 Oct 2019, and glancing at the [releases](https://github.com/tesseract-ocr/tesseract/releases) this was the next and most recent one)