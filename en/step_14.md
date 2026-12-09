## Add a sound

A sound plays each time the tree shares a thought.

![thoughts sprite](images/thought-sprite.png){:width="100px"}

You're still working on the **thoughts sprite**.

## Step 1

Open the **Sounds** tab.

![The Sounds tab in Scratch.](images/sounds-tab.png){:width="450px"}

## Step 2

Click **Choose a Sound**, then pick a sound you like.

![The Choose a Sound button.](images/sound-choose.png){:width="250px"}

## Step 3

Open the **Code** tab.

![The Code tab in Scratch.](images/code-tab.png){:width="450px"}

## Step 4

Play your sound when the happy tree appears.

```blocks3
when I receive [happy mood v]
+start sound (Magic Spell v)
say (item (pick random (1) to (length of [thoughts list v])) of [thoughts list v]) for (2) seconds
```

## Step 5

Play it in your `sad mood`{:class="block3events"} script as well.

```blocks3
when I receive [sad mood v]
+start sound (Magic Spell v)
say (item (pick random (1) to (length of [thoughts list v])) of [thoughts list v]) for (2) seconds
```

## Now run your code

Click the **Green Flag** and click on the tree to check that your sound plays with the thought.
