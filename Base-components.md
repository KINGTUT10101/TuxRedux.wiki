
This page will describe each of the base UI components that come with SUIT.

If you'd like to add your own components to SUIT, look HERE. The BLANK function is also available if you'd like to remove all the base components and start fresh.

# Components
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

## Single input
Single inputs allow users to edit just one line of text. Unfortunately, this component is not quite finished yet, so there's no ability to navigate text with cursor keys, highlight text, or click on specific characters.

# Data options
Any components that need to preserve data between frames (like sliders, checkboxes, or inputs) need to be provided a data table that is stored outside of love.update (). These tables are how these components keep track of their state.

    -- Note how sliderData is declared outside the scope of love.update ()
    local sliderData1 = {value = 0}
    local sliderData2 = {value = 0}
    
    function love.update (dt)
	    tux.callbacks.update (dt)
		
	    -- Also note how each slider has its own data table
	    tux.show.slider ({data = sliderData1}, 150, 300, 200, 50)
	    tux.show.slider ({data = sliderData2}, 150, 500, 200, 50)
    end
If you want to sync two UI items, just reuse the same data table for each of them.
    
    local sliderDataMaster = {value = 0}
    
    function love.update (dt)
	    tux.callbacks.update (dt)
		
	    -- Now both sliders will show the same value
	    tux.show.slider ({data = sliderDataMaster}, 150, 300, 200, 50)
	    tux.show.slider ({data = sliderDataMaster}, 150, 500, 200, 50)
    end

# Common options
Many options are reused among the vanilla components, so they have been documented here once to reduce redundancy.

## colors
Determines the colors of the foreground and background portions of a component. Foreground generally refers to text, while background generally refers to niceslices. 
If no value is provided then the default Tux colors will be used. 

    tux.show.button ({colors = nil}, 450, 350, 100, 200) -- Uses default tux colors

If a single table is provided, it will apply only to the background.

    tux.show.label({colors = {1, 0, 1, 1}}, 450, 350, 100, 200) -- Colors the background red

If a table of the form color.state.colorType.colorTable is provided, then both the foreground and background colors will be set, and the color will depend on the component's state.

    local fullColor = {
	    normal = {
            fg = {1, 1, 1, 1},
            bg = {0.5, 0.5, 0.5, 1},
        },
        hover = {
            fg = {1, 1, 1, 1},
            bg = {0.75, 0.75, 0.75, 1},
        },
        held = {
            fg = {1, 1, 1, 1},
            bg = {0.25, 0.25, 0.25, 1},
        },
    }
    
    tux.show.label({colors = fullColor}, 450, 350, 100, 200) -- Colors the background and foreground depending on the state

## slices
Determines which nineslice objects are used to render the backgrounds of components. There should be one slice for each render state: normal, hover, and held. These slices should be placed into a single table.

    local customSlices = {
        normal = normalSliceObj,
        hover = hoverSliceObj,
        held = heldSliceObj,
    }
    
    tux.show.label({slices = customSlices}, 450, 350, 100, 200) -- Uses custom nineslices

## align
Determines the text's relative horizontal position. Options are bottom, center, and top. Defaults to center.

    tux.show.label({text = "Hello!", align = "top"}, 450, 350, 100, 200) -- Shows "Hello!" at the top of the label

## valign
Determines the text's relative vertical position. Options are left, center, and right. Defaults to center.

    tux.show.label({text = "Bye!", valign = "right"}, 450, 350, 100, 200) -- Shows "Bye!" at the right of the label

## padding
Determines the space between a components outer border and the component's content. Padding values are provided in a table with the following keys: padAll, padX, padY, padLeft, padRight, padTop, padBottom. Each key is optional. For example, if all the keys but padAll are nil and padAll = 20 then a padding of 20 pixels will be applied to each side of the component.

    tux.show.label({padding = {padAll = 20}}, 450, 350, 100, 200) -- 20px padding on each side
    tux.show.label({padding = {padAll = 20, padLeft = 5}}, 450, 350, 100, 200) -- 5px padding on the left and 20px padding on the other sides
    tux.show.label({padding = {padTop = 18}}, 450, 350, 100, 200) -- 18px padding on the top and 0px padding on the other sides

## image
Shows an image somewhere in the component. The image will be placed opposite of the provided alignment values. For example, if valign = "bottom" then the image will be aligned with the top of the component. An image can be anything that is supported by love.graphics.draw ().

    tux.show.label({image = myCustomImage}, 450, 350, 100, 200) -- Shows a label with a custom image object

## iscale
Determines how large the image will be. For example, if scale = 2 then the image will be twice as big. Defaults to 1.

    tux.show.label({image = myCustomImage, scale = 2}, 450, 350, 100, 200) -- Shows our custom image twice as big

## font
Determines which font is used for rendering text. The font should be a LOVE2D [Font object](https://love2d.org/wiki/Font). Defaults to the default font.

    tux.show.label({text = "FooBar", font = myCustomFont}, 450, 350, 100, 200) -- Now our text will have use the custom font

## fsize
Determines the font size of the text. If you supply this without setting the font attribute, it will use the default font instead.

    tux.show.label({text = "FooBar", font = myCustomFont, fsize = 12}, 450, 350, 100, 200) -- Now our text will have use the custom font

## tooltip
Shows text near the user's cursor when it's hovering over a UI item. Tooltip data is provided in a table with the following keys: text and align. Text is a simple string value and align can be either auto, left, center, or right. Auto will move the text so it doesn't render off-screen and is also the default align value.

    tux.show.label ({
        tooltip = {
            text = "This is a tooltip",
            align = "auto",
        }
    }, 150, 150, 250, 100)