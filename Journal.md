### June 5th
- looked at frameworks for optical character recognition (OCR)
- tried tutorials using pytesseract (http://datasynce.org/2017/08/optical-character-recognition/) and the Google Cloud Vision API (https://cloud.google.com/vision/docs/ocr#try_it)

### June 6th
- decided to try implementing the text recognition directly in Swift for easier integration into the app
- downloaded Xcode and tried a tutorial on Tesseract OCR for iOS (https://www.raywenderlich.com/163445/tesseract-ocr-tutorial-ios)
- OCR engine from tutorial works well for clear images but not well for blurry images
- tried tuning engine parameters for better text recognition (black and white vs. grayscale)

TODO: look through tesseract docs to find ways to improve accuracy of text recognition

### June 7th
- no fine tuning of tesseract engine seemed to improve recognition accuracy (tried segmentation parameters, white-listing characters, and alternating between applying a grayscale or bw filter)
- some tutorials recommend doing image preprocessing before passing the image to tesseract (https://github.com/gali8/Tesseract-OCR-iOS/wiki/Tips-for-Improving-OCR-Results)
- integrated GPUImage framework into the project which comes with 125 image filters
- the **AdaptiveThreshold** filter produced more accurate results

TODO: more image-processing? (dealing with skew or stretch), testing accuracy with many images, text parsing 

### June 8th
- altered a tutorial to use the Google Cloud Vision API (makes a JSON request)
- results are highly accurate, even for skewed ingredient lists 

### June 11th
- created basic app with photo taking functionality 
- integrating Google Cloud Vision API into app
- investigating SQLite for storing additive/ingredient lists

### June 12th
- worked on basic string splitting of the OCR output

### June 13th
- took photos of labels for testing 
- want to extract _just_ the ingredients list by starting to search from the word "ingredients" and stopping at a period
- need to also ignore other characters like asterisks in the ingredients list

- considering adding another machine learning component to the app using the "open food facts" dataset
- the dataset contains thousands of food products with ingredient lists and a nutrition scores
- we would try to predict the nutrition score of a product based on its similarity to other products in the dataset

### June 14th
- extracted ingredients list using indexing 
- improved parsing by removing words like "contains" 
- did some pre-processing on the Open Food Facts dataset

### June 15th
- cleaned up ingredient lists some more 
- working on creating a binary vector for each food product, where each entry represents an ingredient 
- will choose most common ingredients to be represented in this vector 

potential issue: binarizer only takes ingredients it has seen from training data to create the vectors.. may result in different size vectors for training and testing?

### June 19th
TODO:
- adapt model in Keras so we can easily integrate into iOS
- finalize app design
- investigate similar apps and start preparing for pitch

### June 20th
TODO:
- use auto-layout to adjust elements for different screen sizes 
- handle OCR failure
- phone testing 
- generate test set
- update interface to include score 
- pre-processing
- tune model (change size of dictionary, plot loss, etc)
- cross-check sugar lists
- email professor back

- work on pitch and slides (tomorrow)
