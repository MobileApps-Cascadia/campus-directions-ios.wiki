# Use Cases

## Use Case #1
**Precondition**: Database contains destination, location paired information.  
**Description**: A splash screen shows for a moment, then the destination screen. A building is chosen from the drop down menu, then the text entry line is touched which brings up a soft keyboard. A room number is entered and the search button is pressed, hiding the keyboard. The QR scanning screen pops up. A QR code is read through the camera which pulls location information into the app. A screen pops up with a simple direction pulled from the apps database (resulting from the specific location and destination combination). App is terminated.   
 **Postcondition**: none Exceptions: QR code could not work (user may have to find another QR code that responds when scanned). A faulty room number could be entered (resulting in an alert that an accurate number is needed).

## Use Case #2
**Precondition**: Database contains destination, location paired information.  
**Description**: A splash screen shows momentarily, then the destination page opens. The radio button for a specific location is touched from the selections listed. The QR scan screen opens. A QR code is read through the camera. The direction screen pops up giving a direction. Under this instruction is a button saying “Scan another QR code” which is pressed to bring up the QR scan screen again. Another code is read and these steps are repeated until the app is terminated.  
**Postcondition**: none. Exceptions: QR code could not work as in the previous case.  