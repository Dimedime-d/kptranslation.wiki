# Scrolling Text

First, I kinda banked on the fact that Kururin Paradise uses SHIFT-JIS encoding to store text, so I just searched the first couple characters in the intro "くるりんむら" whilst browsing the ROM in crystaltile2. 

I noticed this text starts at $A7C08, and I kinda just saw a pattern in the bytes before this text (more documentation on these scriptcode function thingies later)

Starting at $A7BE8:

Code bytes | Function |
------- | -----
06 00 00 00 12 FF FF 7F 0F 00 00 00 | Sets text x-position
06 00 00 00 13 FF FF 7F 95 00 00 00 | Sets text y-position
**0A 00 14 00 18 FF FF 7F** | Stores the actual text in a buffer somewhere

Those last bytes were key to finding the rest of the "scrolling" text. Using some rudimentary Java code to automate this searching process, I was able to find the 370-something text scripts in kp_script.txt.

# Static text

(to be written)