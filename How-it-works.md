# How does it work?

This program takes a few steps to work.

## Step 1 - A Key and Note are selected
  
The key offsets the note later in the program, which is what it really means to _transpose_ something. The form then submits and the data is sent to a JavaScript page.

## Step 2 - The Offset is calculated
  
The Key that was submitted in the form is turned into a number. This number is an offset value that will offset the Note.

## Step 3 - The Note is turned into a number
  
The Note that was entered is now converted into a number. This number will now be offset by the offset value.

## Step 4 - The Note is Transposed

The note is offset by the offset value, and a new number is the new, transposed note.

## Step 5 - The Number is turned back into a Note

The newly transposed number is converted back into an alphabetical note.

**The Note is then written onto the page, fully transposed.**