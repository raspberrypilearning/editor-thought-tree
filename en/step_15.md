## Add thoughts to the sad mood

The sad tree shows a thought too, using a copy of the script you already have.

## Step 1

Click on the **speech sprite**.

![speech sprite](images/speech-sprite.png){:width="100px"}

Right-click the `when I receive`{:class="block3events"} block at the top of your `happy mood`{:class="block3events"} script.

## Step 2

Choose **duplicate**, then click in the code area to drop the copy.

![The block menu with duplicate selected.](images/duplicate-script.png){:width="250px"}

## Step 3

Change the message in the copied script to `sad mood`{:class="block3events"}.

Leave the rest of the script the same.

```blocks3
when I receive [sad mood v]
show
say (item (pick random (1) to (length of [thoughts v])) of [thoughts v])
repeat (5)
wait (0.5) seconds
end
wait (1) seconds
say []
broadcast (end of thought v)
hide
```

## Now run your code

Click the **Green Flag** and click on the tree several times to check that both trees show a thought from your list.

![A thought appears with the sad tree as well as the happy tree.](images/step_15.gif){:width="450px"}

> [!TIP]
>
> Both trees use the same thoughts.
>
> Notice whether the tree's costume changes the way you read the words.
