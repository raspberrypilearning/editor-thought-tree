## Finish the thought

The thought stays on the stage for as long as the tree animation lasts.

You're still working on the **speech sprite**.

![speech sprite](images/speech-sprite.png){:width="100px"}

## Step 1

Wait `0.5` seconds five times, to match the tree animation.

```blocks3
when I receive [happy mood v]
show
say (item (pick random (1) to (length of [thoughts v])) of [thoughts v])
+repeat (5)
wait (0.5) seconds
+end
```

## Step 2

Wait `1` second after the loop, then clear the speech bubble with an empty `say`{:class="block3looks"} block.

```blocks3
when I receive [happy mood v]
show
say (item (pick random (1) to (length of [thoughts v])) of [thoughts v])
repeat (5)
wait (0.5) seconds
end
+wait (1) seconds
+say []
```

## Step 3

Broadcast `end of thought`{:class="block3events"} at the end, then hide the speech sprite.

```blocks3
when I receive [happy mood v]
show
say (item (pick random (1) to (length of [thoughts v])) of [thoughts v])
repeat (5)
wait (0.5) seconds
end
wait (1) seconds
say []
+broadcast (end of thought v)
+hide
```

## Now run your code

Click the **Green Flag** and click on the tree until the happy tree appears, then check that the thought and the happy tree disappear at the end of the animation.

![The thought and the happy tree disappear together.](images/step_13.gif){:width="450px"}
