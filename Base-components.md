This page will describe each of the base UI components that come with SUIT.

If you'd like to add your own components to SUIT, look HERE. The BLANK function is also available if you'd like to remove all the base components and start fresh.

## Button
Buttons are basic clickable boxes that are found in every user interface.

## Label
Labels are like buttons, but they will always use the "normal" render state. They are useful for backgrounds and static text boxes.

## No press zone
No press zones are invisible boxes that will prevent users from interacting with UI items behind itself. They are also useful as invisible/secret buttons.

## Scroll zones
Scroll zones are invisible boxes that will detect when the user tries to scroll the area. Works with both clicks and the scroll wheel.

## Checkbox
Checkboxes are specialized buttons that can be switched between checked and unchecked.

## Toggle
Toggles are just an alternative form of checkboxes. They can be toggled on or off.

## Slider
Sliders allow users to change a value by moving a handle with their cursor. The value will be between 0 and 1, but you can convert it to a more useful number with tux.utils.denormalize.