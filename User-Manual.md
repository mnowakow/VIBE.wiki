Here you can find all basic interactions and concepts that will help you work with your score

In general we try to use as few text as possible to make it as accessible as possible. For this any notation shown in the tool- and sidebar are based on the [Bravura music font.](https://github.com/steinbergmedia/bravura)

# Starting VSE

![Bildschirmfoto 2022-05-13 um 12 21 05](https://user-images.githubusercontent.com/23347162/168264252-6a5cfaa6-feb4-42e2-908d-28fdadb4293a.png)

By default you will see:
* One measure with a treble clef, 4/4 time signature and a measure rest.
* Buttons to manipulate the dimensions of the score directly (add/ delete measures and staves).
* The toolbar containing the following groups:
    * Opening the sidebar
    * Choose input mode
    * Choose note duration
    * Choose punctuation
    * Change note features
    * Replay
    * Import/ Export

The toolbar will be visible at any time.

## Score Manipulator Buttons

<img src="https://user-images.githubusercontent.com/23347162/168106191-2a66eda4-850e-4e33-b1cb-227c5cc06758.png" width="20%" height="20%"/>

These Buttons are meant to expand or reduce the score quickly. 
* Buttons above and below the first staff of the voice will affect the respective direction, e.g.: the `+` over the staff will add a new staff/ voice above. the `-` over the staff will delete the staff/ voice above.
* The +/- buttons at the end of the system will add/ delete one measure at the end (for all staves).


## Sidebar

<img src="https://user-images.githubusercontent.com/23347162/168107337-ecfe87f1-395f-4766-9905-444b9021bc78.png" width="20%" height="20%"/>

Clicking the menu button on the top left of the container will open the sidebar. Clicking it again will close it.
In the top half, more global score options are available such as
* Keys
* Clefs
* Time Signatures

Every Element can be dragged and dropped to their respective position (indicated by an orange marker).

### Keys

![Bildschirmfoto 2022-05-12 um 17 27 52](https://user-images.githubusercontent.com/23347162/168111889-9b29e2fa-48e2-4522-9f90-3d6b6bb34f86.png)


Keys are denoted as their respective symbols as they would appear with a treble clef. Changing the key does not affect the clef.
To change a key you have several options:
1. Drag & drop to a destination. Changing a key this way affects only the target staff.
2. Select a key by clicking on in the score and then selecting it from the list.
3. CAUTION: Double clicking on a Key will change the global key for all staves.

### Clefs

![Bildschirmfoto 2022-05-12 um 17 29 59](https://user-images.githubusercontent.com/23347162/168112305-f57a8934-c849-4756-97ba-788dedc9d9d2.png)

Clefs are denoted as their respective symbols.
To change a clef you have several options:
1. Drag & drop to a destination. Changing a clef this way affects only the target staff.
2. Select a clef by clicking on in the score and then selecting it from the list.


### Time Signatures

![Bildschirmfoto 2022-05-12 um 17 30 48](https://user-images.githubusercontent.com/23347162/168112528-cfa73106-895e-4c41-8e34-9e0d69bfe02f.png)

Time signatures have to be configured within the list: numerator/denominator.
To change a time signature you have several options:
1. Drag & drop the field to a destination 
2. Select a clef by clicking on in the score and then selecting it from the list.

Changing a time signature always applies for all staves over and below the target.

### The lower half 
This space is a list of [[annotations]]. 
Clicking a list item will highlight the annotation in the score.  
Double clicking list item make the item and the annotation modifiable.

## Toolbar Groups

### Duration Selection 
![Bildschirmfoto 2022-05-16 um 09 47 28](https://user-images.githubusercontent.com/23347162/168544251-b0330898-2193-47db-9297-73754cc670c4.png)

*Left box: base durations group, right box: punctuation group*

Durations for notes and rests can be selected as depicted by the icons. Only one button of each group can be active. 

Changing a duration can be done by:
1. Select all relevant elements.
2. Push duration button.

* Shortening durations will result in a splitting in one element of the selected duration and the remainder as rests.
* Prolonging durations will result in prolonging all elements without deleting following notes. Measures cannot be overfilled with this method

### Modulators
![Bildschirmfoto 2022-05-16 um 09 55 20](https://user-images.githubusercontent.com/23347162/168545498-2856f23a-a093-4565-b570-e9e07ccda364.png)

1. Rest
    * Following inputs will be inserted as rests of selected duration
    * Selected notes will be changed to a rest of equal length
2. Tie/ Slur (*missing icon*)
   * Selected elements of different pitch will be slurred
   * Two notes of equal pitch will be tied
3. Beam
    * Beams can be only applied, if all selected elements can have beams (8th, 16th, ...)
    * If **all** selected notes have **no** beam: all notes will be grouped under the beam     
    * If **all** selected notes have beam: beam will be broken up
    * If **at least one note** has no beam: beam will be broken up
    * If a group within one beam is selected: beam will be interrupted on left- and rightmost edge of the group
4. \- 8. Alterations 
    * Clicking the button will apply the selected alteration to the note.
    * Neutral signs should not be displayed if it fits the given key.

### Replay
![Bildschirmfoto 2022-05-16 um 10 10 20](https://user-images.githubusercontent.com/23347162/168548098-dfdf6fb0-7b84-4e0e-b7d5-41d20590888f.png)

1. Play/Pause Button
    * Click: Play score starting with marked element, else from beginning
    * Click again: Pause music
2. Rewind to beginning

Keyboard Shortcuts:
* Play: `Shift + Space`
* Pause: `Shift + Space` (while playing)
* Rewind: `Esc`

### Import/Export
![Bildschirmfoto 2022-05-16 um 10 14 10](https://user-images.githubusercontent.com/23347162/168548814-b5d683b8-d31a-460b-8bda-7bc74c1e06bc.png)

1. Import MEI/ MusicXML
    * Currently supports uncompressed musicxml (*.musicxml) and mei files.
2. Export MEI
    * Export the MEI of the current score directly to your default download folder.
    * Naming: *YYYYMMDD*\_*HHMMSS*\_vseScore\_*htmlContainerName*.mei
        * Example: 20220416_101645_vseScore_vse-container1.mei


## Input Modes

![Bildschirmfoto 2022-05-13 um 12 16 57](https://user-images.githubusercontent.com/23347162/168263567-67bc1283-479a-4f0d-bf0b-b8e8cfb2bec2.png)

Starting VSE there is no way to input a note. For this you first have choose from a mode which will allow you to interact with the score in different ways. Clicking on the button opens a drop down menu with this options
* Mouse Input
* Keyboard Input
* Annotations

Clicking this button again will deselect all modes.


Each mode will open with a second toolbar which contains options for the respective type of interaction.

### Global Interactions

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


#### Undo/Redo
Annotations can only be undone/ redone in annotation mode. 

`Ctrl + z`: undo last action

`Ctrl + y`: redo last action

`Esc`: Unselect all

#### Copy/ Paste
Sequences of notes/ rests can copied and pasted (`Ctrl + c` `Ctrl + v`). Pasting does not violate insertionbehavior.

In click mode a reference element has to be selected. Pasting will always overwrite the selected element.

In key mode pasted elements will be added after the cursor.


### Behavior Basics

* Notes/ Rests can not be inserted to overfill the bar. 
    * Trying to insert a note/ rest that should result in an overfilled bar, will cause no effect.
* Overfilling state is not generally illegal. 
    * E.g. changing the time signature from 4/4 to 3/4 will not effect the contents of the following measures, so that the bars can be in an overfilled state.
* Empty measures will always be displayed with a measure rest.
* Focused measures are always highlighted by a shadow.
* Selected elements are filled red.
* Notes and rests can be deleted (except measure rests)
    * Deleted notes turn into rests of equal length. 
    * Deleted rests are not replaced.
* Accidentals can be selected and deleted separately.
* By default placing a note/ rest left from an existing note/ rest will shorten it by the amount of the new element and if necessary completely deleted. This is indicated by the switch `Replace` in mode dependent toolbars. Clicking it changes it to `Insert`, which allows the notes to be inserted without effecting the duration of the following.

 
### Mouse Input

<img src="https://user-images.githubusercontent.com/23347162/168268603-970259eb-0479-404b-a0fc-37cc574e650a.png" width="auto" />

The score can be changed entirely by mouse.

Your mouse cursor is followed by a transparent gray circle ("Phantom") **representing the vertical position** of the note. 

#### Placing Notes/ Rests

<img src="https://user-images.githubusercontent.com/23347162/168269785-11210e08-6c3f-4c6c-8e30-4a1c57881d6b.png" hight="200rem" width="auto" />

Clicking will result in positioning the note relative to its neighboring notes/ rests. For example: Clicking according to the picture above will place the note at the first position, since the measure is technically empty:
 
<img src="https://user-images.githubusercontent.com/23347162/168270238-
![Bildschirmfoto 2022-05-13 um 17 20 01](https://user-images.githubusercontent.com/23347162/168315196-de38cf4c-4582-4630-9ee9-a6aff5ab780f.png)
bbd2d91e-04b1-489c-81f4-a65dff377931.png" height="200rem" width="auto" />

#### Writing a chord

When the phantom note is close enough to the vertical position an existing note in the focused measure, it will snap to this position and change color (according to the voice in that staff). Clicking will result in a chord.

<img src="https://user-images.githubusercontent.com/23347162/168289465-44f9a054-85db-4e92-a62b-ee31aecf93f9.png" height="200rem" width="auto"/>
<img src="https://user-images.githubusercontent.com/23347162/168291193-4769be07-d4c4-4d63-b99e-1f59417a7ac9.png" height="200rem" width="auto" />

Snapping can also occur with a rest. In this case the rest will be replaced with a note of equal length, if the rest switch is not activated (red square right). In the example below the click would change into a quarter note, despite having half note selected (red square left))

<img src="https://user-images.githubusercontent.com/23347162/168290389-c3481f72-3bf8-47b1-94dc-214556eb81bd.png" height="200rem" width="auto" />




### Keyboard Input

<img src="https://user-images.githubusercontent.com/23347162/168315229-2e62fcd8-2da0-4e91-a3c4-9a51dce0a3a8.png" height="auto" width="auto" />

The notes and rests in the score can be manipulated by keyboard actions. The position of the input will be displayed by a flashing cursor similar to text editors. The sequence of entered elements first stays red for further alterations.

<img src="https://user-images.githubusercontent.com/23347162/168320830-3b35ad21-50a9-4c13-806a-24312795c737.png" height="200rem" width="auto"/>

#### Key List & shortcuts (only in Keyboard Mode)
* c,d,e,f,g,a,b: pitch names (also the german h is included)
* backspace: delete element to the left, or highlighted chord
* Arrow Keys: Navigate through the score


#### Custom toolbar 

* Chord switch:

![Bildschirmfoto 2022-05-13 um 17 38 35](https://user-images.githubusercontent.com/23347162/168318615-371459c4-967e-4d6a-8375-4fd9d81ea460.png)

The chord switch allows for entering chords. When selecting a note or a chord this option is displayed by a transparent gray rectangle over the element. This is also applicable with rests (except measure rests)

* Register buttons:

![Bildschirmfoto 2022-05-13 um 17 45 06](https://user-images.githubusercontent.com/23347162/168319741-0dfd681d-bfa8-43ac-a206-c04732a6ba86.png)

Notes will be placed in the selected register.


### Annotations

We define annotations as elements that contribute to the analysis of the score. These are usually displayed within the score and can be edited from this view, so that reference can be made clear. 

Annotation can only be undone/ redone when in annotation mode. Shortcuts will have no impact on the score.

Annotations can only be moved, when the sidebar is closed.

These annotations can be made:
* Custom Highlight Box
* Plain text box
* Linked text box
* Harmony

#### Custom Highlight Box

This box is just for highlighting areas in the score. It can be changed in size and position and linked to a linked text box.

* Create 
    * Click and drag over score.
* Modify
    * Hover over the box and cursor will change depending on position (edges or middle).
* Delete
    * Select: Backspace

#### Text box

![Bildschirmfoto 2022-05-16 um 11 50 25](https://user-images.githubusercontent.com/23347162/168566609-f065e151-087a-4454-a95b-0b9f72bb963d.png)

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


#### Linked Text Box

![Bildschirmfoto 2022-05-16 um 12 00 32](https://user-images.githubusercontent.com/23347162/168568610-17c35774-d4da-49be-97d7-abd19f877648.png)

This text box will make a link (dotted blue line) to the closest note/ rest 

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
        * Highlight Boxes

*Dragging will always create gray selection box over the targeted element (except highlight box)*

<img src="https://user-images.githubusercontent.com/23347162/168590275-74a7fb26-0a55-4023-bc98-0a7969e5637f.png" heigth="200rem" width="auto" />

* Delete
    * Select: Backspace

#### Harmony 
![Bildschirmfoto 2022-05-16 um 12 24 46](https://user-images.githubusercontent.com/23347162/168572946-ba81ac88-9021-4cdd-9fb3-5819da4e5edc.png)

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



