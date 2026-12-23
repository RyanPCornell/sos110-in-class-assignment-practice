# SOS 110 · Practice Assignment: Map a Biome as a System

A nine-slide web deck for the Practice Assignment (Module 1): a one-page system
diagram of a biome.

**Live:** https://ryanpcornell.github.io/sos110-in-class-assignment-practice/

1. Title
2. Announcements, with the live attendance roll call on the `?host` copy
3. The assignment sheet
4. Choose a biome
5. What your diagram needs
6. Arrows and feedback loops
7. Before you submit
8. How to use the SET Builder (video)
9. The Module 1 SET Builder

The `?host` copy also shows the day's in-class code, which students enter in the builder.

No build step. The only external requests are Google Fonts, Firebase, and the video on the
SET Builder site.

## Running it in class
Open the live link. Press <kbd>→</kbd> / <kbd>space</kbd> or click to advance;
<kbd>M</kbd> or the ☰ button opens the slide menu.

Add `?host` to the URL for the instructor copy, which gets the **Attendance**
button on slide 2. Pick the section from the dropdown, press **Attendance** to
open the sign-in pop-up on every student's copy, then **Submit Attendance** to
close the roll call and mail the roster.

## Built from
`_deck-builder/module1_assignment.py` + `_deck-builder/module1_set_builder.py`
(not in this repo — this is the built output).

    DECK_OUT=".../module-1-assignment-web/index.html" python3 module1_assignment.py

`firebase-config.js` holds the Firebase web config and the attendance endpoints.
Those values are not secrets — they ship in every web page that uses them, and
access is controlled by the Firestore security rules. No student data is written
to Firestore; attendance goes straight from the browser to a Google Form.
