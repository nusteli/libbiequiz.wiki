
# Question/Answer Images
## Background

## Steps

# QR Images
## Background
If a participant gets the question correct, they can scan a QR code to input their details to get a small token. Please change this QR code for your event.
## Steps
1. Assuming you already have a QR code generated, name the image file as your event name
2. Find the [qr folder](https://github.com/nusteli/libbiequiz/tree/main/qr)
3. Click Add file > Upload files > Drop your QR code image file in > Commit changes
4. Use this template to get the RAW link for the QR code
>https://raw.githubusercontent.com/nusteli/libbiequiz/main/qr/FILENAME.png
5. Go to config/event-qr.json
6. Click on the pencil icon to edit
7. Input a comma at the end of the current LAST } and press enter
8. Paste this template with the EventKey of your event and RAW link of your QR code
> { "eventKey": "EVENTKEY", "qrImageUrl": "https://raw.githubusercontent.com/nusteli/libbiequiz/main/qr/FILENAME.png" }
