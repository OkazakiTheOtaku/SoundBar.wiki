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

## Step 4 - Adding sounds

Now is actually time to add the sounds, isn't it? In step 3, you should have wrote in something under 
>NSButton(title: "****"

The part in the asterisks is what the .mp3 file *must* be named, case sensitive.
For example, my line was 
>let button = NSButton(title: "laugh", target: self, action: #selector(handleSound))

So my .mp3 would be called "laugh".

Once you have your .mp3, you have to import it. Generally, you'll want to keep it in the directory of the rest of the files you cloned or downloaded from GitHub.

On the left side of the Xcode window there is the sidebar:
![](http://i.imgur.com/gSTRchD.png)

Right click on any of the folders in the sidebar (although I recommend "sounds") and import the audio files that are named.

## Step 5 - Compiling
Now you have that, you can hit the play button above the sidebar, and run the application. If you are on a 2016 rMBP, you will see the buttons on your Touch Bar, and test them out. If you are not, you can go to the Menu Bar for Xcode and go to Window-->Show Touch Bar to get a virtual one on your screen.

## Step 6 - What's next?

That's up to you. If you wish to make an app icon, you can do so (although that isn't covered here).
Currently there is no scrolling mechanism, so you'll need to only put as many buttons as you can fit. Feel free to try to add a scrolling bar.