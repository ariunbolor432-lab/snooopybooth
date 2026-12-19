# Snooopybooth: User Scenarios

Snooopybooth is a free web photobooth that runs in the browser. Users take or upload photos, decorate the picture, and download it.

**Actor:** Visitor (anyone who opens the web page). All names below are fictional.

## Scenario 1: Making a 2-photo strip (normal case)

1. Mia opens `http://localhost:5000`. The page shows an empty picture and the control panels.
2. In step 1 she clicks **2 photos**. The picture now has two slots.
3. In step 2 she clicks **Start camera** and allows the browser to use the camera.
4. She clicks **Take all (timer)**. The page counts 3-2-1 before each photo and fills both slots.
5. In step 3 she clicks the **Pink** frame preset and the **Sepia** filter.
6. In step 4 she clicks **Use a quote as my caption**. The first quote appears on the picture.
7. In step 5 she adds a star emoji and drags it to a corner.
8. In step 6 she clicks **Download picture** and receives a PNG file.

**Result:** the downloaded picture matches what she saw on the screen.

## Scenario 2 (exception case): Invalid actions and a blocked camera

1. Mia opens the page and immediately clicks **Download picture** before adding any photo.
   The page shows an alert, "Take or upload a photo first!", and downloads nothing.
2. She clicks **Add** in the Words sticker row with an empty box. The page shows "Type some words first!" and adds nothing.
3. She clicks **Bigger** without selecting a sticker. The page shows "Click a sticker first!".
4. She clicks **Start camera** but blocks camera access. The page shows a message explaining how to allow the camera, and the capture buttons stay disabled.
5. She uses the **upload** field to choose an image from her computer instead, and continues normally.

**Result:** no wrong data is saved, every invalid action gets a clear message, and the user can still finish by uploading images.

## Scenario 3: Reusing own sticker pictures

1. The user uploads a picture with a white background in the Stickers panel (the option **Remove white background** is ticked).
2. The page removes the white background, trims the picture and puts it in the tray.
3. The user clicks it to place it on the photo, then makes it bigger and rotates it.
4. The user closes and reopens the page. The sticker is still in the tray because it is saved in the browser.
