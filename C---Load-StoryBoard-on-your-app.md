[previous](https://github.com/SKbarbon/Flet_StoryBoard/wiki/B---The-editor)

## ok 😇..
After you save your changes on the StoryBoard editor, you may want to load it on your app.

## Load StoryBoard.
We can load the storyboard using `LoadStoryBoard` class.

This is a code example of how you would like to load the file:

```python
# import the library
from Flet_StoryBoard import LoadStoryBoard, StoryBoard

# create a target function of the front-end
def main (st:StoryBoard):
    pass

# start loading
LoadStoryBoard(main, "myUI.fletsb")
```

So simple right 🤯‽!

You might asking, what is `StoryBoard` class that in the `main` function args ?
Follow this to know:

[Next](https://github.com/SKbarbon/Flet_StoryBoard/wiki/D---%60StoryBoard%60-class)