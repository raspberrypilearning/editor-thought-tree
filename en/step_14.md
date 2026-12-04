## Say something

Make the thoughts sprite say 'hello'.

![thoughts sprite](images/thought-sprite.png){:width="100px"}

You're still working on the **thoughts sprite**.

## Step 1

Add the blocks to say a message for `2` seconds.

```blocks3
+when I receive [happy mood v]
+say [Hello!] for (2) seconds
```

## Step 2

Right-click the `when I receive`{:class="block3events"} block and choose **duplicate**, then click in the code area to drop the copy.

![The block menu with duplicate selected.](images/duplicate-script.png){:width="250px"}

## Step 3

Change the message in the copy to `sad mood`{:class="block3events"}.

```blocks3
+when I receive [sad mood v]
+say [Hello!] for (3) seconds
```

## Now run your code

Click the **Green Flag** and click on the tree to check that a speech bubble says Hello! with either tree.

![A speech bubble saying Hello! beside the tree.](images/step_14.gif){:width="450px"}
