The master branch is very much a "blank" entry. It's not meant for straight compilation and use.
As you can see, there are no specific sounds put in; there are just placeholders for your customization.
## Step 1 - Making Identifiers
![](http://i.imgur.com/Pp4Lukc.png)

The format is as follows:
>static let *** = NSTouchBarItemIdentifier("****")

Replace the asterisks with the sound you plan to use.
For example, if I wanted to make 2 laughing sound buttons, I would perhaps do this:
>static let laugh = NSTouchBarItemIdentifier("laugh")

>static let chuckle = NSTouchBarItemIdentifier("chuckle")

You would do this for the amount of buttons you would want to use later on.

## Step 2 - Setting Them as Default
Continuing, as noted in the code files itself, you must add your identifiers you made above to the default list.
![](http://i.imgur.com/D1EVgqJ.png)

Using my example from before, my line would become:
>touchBar.defaultItemIdentifiers = [.laugh, .chuckle]

## Step 3 - Assigning Actions and Sounds
Scroll down until you see this:

![](http://i.imgur.com/4Cty94c.png)

Essentially, you want to change the area that starts with "case" and ends with "touchBarItem" and duplicate it to make your buttons.

Using my example from before, I would edit the two that are there so that they say:

>case NSTouchBarItemIdentifier.laugh:

>let button = NSButton(title: "laugh", target: self, action: #selector(handleSound))

>touchBarItem.view = button

>return touchBarItem

and

>case NSTouchBarItemIdentifier.chuckle:

>let button = NSButton(title: "chuckle", target: self, action: #selector(handleSound))

>touchBarItem.view = button

>return touchBarItem
