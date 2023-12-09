Here you can find all basic interactions and concepts that will help you work with your score

In general we try to use as few text as possible to make it as accessible as possible. For this any notation shown in the tool- and sidebar are based on the [Bravura music font.](https://github.com/steinbergmedia/bravura)

# Starting VIBE

![image](https://github.com/mnowakow/VIBE/assets/23347162/6fc15f30-7440-47a1-ba28-ecce68fd99df)

By default you will see:
* One measure with a treble clef, 4/4 time signature and a measure rest.
* Buttons to manipulate the dimensions of the score directly (add/ delete measures and staves, add voice to staff).
* The toolbar containing the following groups:
    * Opening the sidebar
    * Open Notation Tab
        * Choose note duration
        * Choose punctuation
        * Change accidentals
        * Change accentuation
        * Change note grouping
    * Playback
    * Zoom
    * Coloring (Can be used for score elements and annotation text boxes)
    * Import Audiofile
    * Import Music Markup (MusicXML or MEI)
    * Export MEI
    * "BBoxes" (for debugging purposes)

The toolbar will be visible at any time.

## Score Manipulator Buttons
![image](https://github.com/mnowakow/VIBE/assets/23347162/a6598ad3-32cc-4304-aed7-887894f7bf2e)

These Buttons are meant to expand or reduce the score quickly. 
* Buttons above and below the first staff of the voice will affect the respective direction, e.g.: the `+` over the staff will add a new staff/ voice above. the `-` over the staff will delete the staff/ voice above.
* The +/- buttons at the end of the system will add/ delete one measure at the end (for all staves).
* The numbered buttons left of the staves indicate the current active voice. A new voice can be added by just clicking on the number. The voice is only created after clicking the voice number for the first time.


## Sidebar
![image](https://github.com/mnowakow/VIBE/assets/23347162/211acd68-f282-4d52-ad89-82a026dba6a0)

Clicking the menu button on the top left of the container will open the sidebar. Clicking it again will close it.
In the top half, more global score options are available such as
* Keys
* Clefs
* Time Signatures
* Midi Input Device

Every element can be dragged and dropped to their respective position (indicated by an orange marker).

### Keys

![image](https://github.com/mnowakow/VIBE/assets/23347162/fb36db5f-2b19-4325-bcb5-d081d82b6ea4)


Keys are denoted as their respective symbols as they would appear with a treble clef. Changing the key does not affect the clef.
To change a key you have several options:
1. Drag & drop to a destination. Changing a key this way affects only the target staff.
2. Select a key by clicking on in the score and then selecting it from the list.
3. CAUTION: Double clicking on a Key will change the global key for all staves.

### Clefs

![image](https://github.com/mnowakow/VIBE/assets/23347162/8f263a48-c8ec-47f7-8493-3c2758b9bd46)

Clefs are denoted as their respective symbols.
To change a clef you have several options:
1. Drag & drop to a destination. Changing a clef this way affects only the target staff.
2. Select a clef by clicking on in the score and then selecting it from the list.

### Midi Input Device Selection
Select a Midi Input Device you connected to your computer. All Input devices will be recognized automatically. E.g. select a midi keyboard to enter pitches in the selected voice/ staff.


### Time Signatures

![Bildschirmfoto 2022-05-12 um 17 30 48](https://user-images.githubusercontent.com/23347162/168112528-cfa73106-895e-4c41-8e34-9e0d69bfe02f.png)

Time signatures have to be configured within the list: numerator/denominator.
To change a time signature you have several options:
1. Drag & drop the field to a destination 
2. Select a time signature by clicking on in the score and then changing it's values in the sidebar.

Changing a time signature always applies for all staves over and below the target.

### The lower half 
This space is a list of [[annotations]]. 
Clicking a list item will highlight the annotation in the score.  
Double clicking list item make the item and the annotation modifiable.

## Notation Tab

![image](https://github.com/mnowakow/VIBE/assets/23347162/08f6e964-075c-4fcb-9404-f9767a0019c7)


### Duration Selection 
![Bildschirmfoto 2022-05-16 um 09 47 28](https://user-images.githubusercontent.com/23347162/168544251-b0330898-2193-47db-9297-73754cc670c4.png)

*Left box: base durations group, right box: punctuation group*

Durations for notes and rests can be selected as depicted by the icons. Only one button of each group can be active. 

Changing a duration can be done by:
1. Select all relevant elements.
2. Push duration button.

* Shortening durations will result in a splitting in one element of the selected duration and the remainder as rests.
* Prolonging durations will result in prolonging all elements without deleting following notes. Measures cannot be overfilled with this method

### Further Notation Features

![image](https://github.com/mnowakow/VIBE/assets/23347162/736fa96f-30b8-4505-80dd-66cc0ffbc907)
* Grouping
    * Tuplets
        * Groups the selected sequence of notes into the tuplet of the corresponding number. E.g. 3 notes selected = triplet, 4 notes selected = quartuplet, 5 notes selected = quintuplet, etc. 
    * Tie/ Slur
        * Selected elements of different pitch will be slurred
        * Two notes of equal pitch will be tied
    * Beam
        * Beams can be only applied, if all selected elements can have beams (8th, 16th, ...)
        * If **all** selected notes have **no** beam: all notes will be grouped under the beam     
        * If **all** selected notes have beam: beam will be broken up
        * If **at least one note** has no beam: beam will be broken up
        * If a group within one beam is selected: beam will be interrupted on left- and rightmost edge of the group

![image](https://github.com/mnowakow/VIBE/assets/23347162/fa64f76a-33c4-4344-95e3-7d2d04f7d8b6)
* Accents
    * Clicking the button will apply the selected accent to the note.
    * Selecting a note will highlight any accent active for this note.
    * Clicking an active accent will delete the accent.

![image](https://github.com/mnowakow/VIBE/assets/23347162/f25214bd-3319-4515-9a46-77886e5a7b4d)
* Accidentals 
    * Clicking the button will apply the selected accidental to the note.
    * Neutral signs should not be displayed if it fits the given key.
    * Selecting a note will highlight the accidental active for this note.
    * Clicking an active accent will delete the accent.

### Playback
![Bildschirmfoto 2022-05-16 um 10 10 20](https://user-images.githubusercontent.com/23347162/168548098-dfdf6fb0-7b84-4e0e-b7d5-41d20590888f.png)

1. Play/Pause Button
    * Click: Play score starting with marked element, else from beginning
    * Click again: Pause music
2. Rewind to beginning

Keyboard Shortcuts:
* Play: `Shift + Space`
* Pause: `Shift + Space` (while playing)
* Rewind: `Esc`


### Zoom
![image](https://github.com/mnowakow/VIBE/assets/23347162/08e38c85-5135-4c80-82ba-6b367116ceba)

1. Zoom Out (by 10%)
2. Zoom In (by 10%)

### Color
![image](https://github.com/mnowakow/VIBE/assets/23347162/a08d6fb0-efed-43f5-87de-7dd6d8271dd1)

Change the color of a selected item in the score. This can be applied to all selectable elements and annotations. 
1. Select an element.
2. Open the color widget and double click the color.


### Import/Export
![image](https://github.com/mnowakow/VIBE/assets/23347162/73313b3a-e7f0-41b6-88b0-b72f59c56fa9)

1. Import Audiofile
    * Import a wav or mp3 file to align with the given score via a external service. A Player widget and two new buttons appear left of "Import Audiofile".

    ![image](https://github.com/mnowakow/VIBE/assets/23347162/38a48043-822f-40b2-98f5-9446720e1d39)

    * If the service cannot be reached, a manual alignment by measure is possible. The procedure is as follows:
        1. Import an audio file (mp3 or wav).
        2. Import a MusicXML or MEI file (Import Score). This will override all of the current notation.
        3. Be sure that the Rec-Button left of the player is selected (black background).
        4. After starting the player you hear beeps and see a countdown on the button from 5 to 1 (last beep will be significantly longer).
        5. After the last beep the actual music starts. By tapping the space bar you mark the start of each new measure. The marked measure will be highlighted immediately. 
            * You can correct your alignment by dragging the scrollbar of the player (the measure assigned to the timecode will be highlighted respectively). For best results start the sound file one measure earlier than the mistake. From this point on the rest of the sound file has to be aligned again.
        6. Export the alignment json ("Export Alignment"-Button left of Rec)

1. Import Score
    * Currently supports uncompressed musicxml (*.musicxml) and mei files.
2. Export MEI
    * Export the MEI of the current score directly to your default download folder.
    * Naming: *YYYYMMDD*\_*HHMMSS*\_vseScore\_*htmlContainerName*.mei
        * Example: 20220416_101645_vseScore_vse-container1.mei

## Annotation Tab

![image](https://github.com/mnowakow/VIBE/assets/23347162/1edb1532-a5a6-47a9-910d-d72aa5313b84)
![image](https://github.com/mnowakow/VIBE/assets/23347162/1dd6eec2-b90a-4926-8db9-f87fcfc2034d)



We define annotations as elements that contribute to the analysis of the score. These are usually displayed within the score and can be edited from this view, so that reference can be made clear. 

Annotations (including harmonies) can be modified at any time.

These annotations can be made:
* Plain text box
* Sticky text box (Text with a link)
* Harmony

<!-- #### Custom Highlight Box

This box is just for highlighting areas in the score. It can be changed in size and position and linked to a linked text box.

* Create 
    * Click and drag over score.
* Modify
    * Hover over the box and cursor will change depending on position (edges or middle).
* Delete
    * Select: Backspace
-->

### Text box

This text will be static and wont move with any changes. 

* Create
    * Double clicking in the score will create a white text box with a black border. 
* Modify
    * Click: blue dotted outline. Box can be moved and scaled.
    
    ![Bildschirmfoto 2022-05-16 um 11 58 53](https://user-images.githubusercontent.com/23347162/168568275-a166a4e3-1071-4ac4-870d-a286407b9d81.png)

    * Double click: blue solid outline. Text can be modified.

    ![Bildschirmfoto 2022-05-16 um 11 58 11](https://user-images.githubusercontent.com/23347162/168568414-f3882c5b-fc54-4ebc-a78f-bab37a90effb.png)

    * Text can be modified from sidebar.
* Delete
    * Select: Backspace


#### Sticky Text Box


This text box will make a link (dotted blue line) to the closest note/ rest. By changing the score (e.g. adding new staves, measures, changing size) the text box will always stay relative to its linked element.

* Create
    * Double clicking in the score will create a yellow "post-it-like" box with a link (dotted blue line)

    <img src="https://user-images.githubusercontent.com/23347162/168589938-cd445a4c-7ae0-4f43-a314-9e7eec1bfe4b.png" height="200rem" width="auto" />
* Modify
    * Click on box : blue dotted outline. Box can be moved and scaled.

    <img src="https://user-images.githubusercontent.com/23347162/168590094-2cac6b0a-efd7-45e7-ab80-9c34fe938ac0.png" height="200rem" width="auto" />

    * Double click on box: blue solid outline. Text can be modified.
    
    <img src="https://user-images.githubusercontent.com/23347162/168590166-10fe1acb-4c43-4f12-9989-75fa53456f5d.png" height="200rem" width="auto" />

    * Text can also be modified from the sidebar.
    * When selected: target anchor of the link can be dragged to
        * Staves
        * Measures
        * Notes/ Rests/ Chords

*Dragging will always create a gray selection box over the targeted element*

<img src="https://user-images.githubusercontent.com/23347162/168590275-74a7fb26-0a55-4023-bc98-0a7969e5637f.png" heigth="200rem" width="auto" />

* Delete
    * Select: Backspace

### Harmony 

When selecting this option, notes will be highlighted red by hovering over the score. The highlighted note will be the target for the harmony. 

* Create:
    * Click when element is highlighted. A text box will appear under the cursor.

    <img src="https://user-images.githubusercontent.com/23347162/168573699-f55b0c2d-8ae9-4b60-b2d1-ff39e785f188.png" height="200rem" width="auto" />

* Modify
    * Double click on harmony (in any mode): Text can be changed in opening text box. Confirm with `Enter` otherwise text box will close without change.
     <img src="https://user-images.githubusercontent.com/23347162/168574091-cc363b86-8d1e-4915-a146-8bcc10ec3d17.png" height="200rem" width="auto" />

* Delete:
    * Double click on harmony (in any mode): Delete text from text box. Confirm with `Enter` otherwise text box will close.
    * Delete the reference note (same vertical position as harmony) 




## Global Interactions

These Interactions will work in any mode, also when no mode is selected.

#### Selecting Elements by mouse
|     | Click | Dragwindow | Double click |
| --- | :---: | :---: | :---: |
| Note | X | X | |
| Rest | X | X | |
| Clef | X | | |
| Time Signature | X | | |
| Key Signature | X | | |
| Accidentals | X | | |
| Harmony Annotation | | | X |


### Undo/Redo
Annotations can only be undone/ redone in annotation mode. 

`Ctrl + z`: undo last action

`Ctrl + y`: redo last action

`Esc`: Unselect all

### Copy/ Paste
Sequences of notes/ rests can copied and pasted (`Ctrl + c` `Ctrl + v`). Pasting does not violate insertionbehavior.

In click mode a reference element has to be selected. Pasting will always overwrite the selected element.

In key mode pasted elements will be added after the cursor.

### Shortcuts
All buttons in the second toolbar are mapped to the numbers 1 - 9 and 0 on the keyboard. Whereas 1 is the leftmost button, 2 the second button, etc. 0 represents the 10th button.


### Behavior Basics

* Notes/ Rests can not be inserted to overfill the bar. 
    * Trying to insert a note/ rest that should result in an overfilled bar, will cause no effect.
* Overfilling state is not generally illegal. 
    * E.g. changing the time signature from 4/4 to 3/4 or creating a tuplet will not effect the contents of the following measures, so that the bars can be in an overfilled state.
    * When an overfill occurs, a gray "!+" will appear over the bar line at the end of the respective measure.
* Empty measures will always be displayed with a measure rest.
* Focused measures are always highlighted by a shadow.
* Selected elements are filled red.
* Notes and rests can be deleted (except measure rests)
    * Deleted notes turn into rests of equal length. 
    * Deleted rests are not replaced.
* Accidentals can be selected and deleted separately.
* By default placing a note/ rest left from an existing note/ rest will shorten it by the amount of the new element and if necessary completely deleted. This is indicated by the switch `Replace` in mode dependent toolbars. Clicking it changes it to `Insert`, which allows the notes to be inserted without effecting the duration of the following.

## Input Modalities

### Mouse Input

The score can be modified entirely by mouse.

The mouse cursor is followed by a transparent gray circle ("Phantom") **representing the vertical position** of the note. 

#### Placing Notes

<img src="https://user-images.githubusercontent.com/23347162/168269785-11210e08-6c3f-4c6c-8e30-4a1c57881d6b.png" hight="200rem" width="auto" />

Clicking will result in positioning the note relative to its neighboring notes/ rests. For example: Clicking according to the picture above will place the note at the first position, since the measure is technically empty:
 
<img src="https://user-images.githubusercontent.com/23347162/168270238-
![Bildschirmfoto 2022-05-13 um 17 20 01](https://user-images.githubusercontent.com/23347162/168315196-de38cf4c-4582-4630-9ee9-a6aff5ab780f.png)
bbd2d91e-04b1-489c-81f4-a65dff377931.png" height="200rem" width="auto" />

#### Writing a chord

When the "phantom note" is close enough to the vertical position an existing note in the focused measure, it will snap to this position and change color (according to the voice in that staff). Clicking will result in a chord.

<img src="https://user-images.githubusercontent.com/23347162/168289465-44f9a054-85db-4e92-a62b-ee31aecf93f9.png" height="200rem" width="auto"/>
<img src="https://user-images.githubusercontent.com/23347162/168291193-4769be07-d4c4-4d63-b99e-1f59417a7ac9.png" height="200rem" width="auto" />


### Keyboard Input

<img src="https://user-images.githubusercontent.com/23347162/168315229-2e62fcd8-2da0-4e91-a3c4-9a51dce0a3a8.png" height="auto" width="auto" />

The notes and rests in the score can be manipulated by keyboard actions. The position of the input will be displayed by a flashing cursor similar to text editors. The sequence of entered elements first stays red for further alterations.

<img src="https://user-images.githubusercontent.com/23347162/168320830-3b35ad21-50a9-4c13-806a-24312795c737.png" height="200rem" width="auto"/>

#### Key List & shortcuts (only in Keyboard Mode)
* c,d,e,f,g,a,b: pitch names (also the german h is included)
* backspace: delete element to the left, or highlighted chord
* Arrow Keys: Navigate through the score



