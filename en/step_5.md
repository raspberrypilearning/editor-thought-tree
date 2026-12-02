## Choose the happy tree

The number `1` sends the `happy mood`{:class="block3events"} message.

![original tree sprite](images/original-tree-sprite.png){:width="100px"}

You're still working on the **original tree sprite**.

## Step 1

Add an empty `if then`{:class="block3control"} block below `hide`{:class="block3looks"}.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
+if <> then
+end
```

## Step 2

Check whether `choose mood`{:class="block3variables"} is `1`.

Use an `equals`{:class="block3operators"} block in the condition.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
if <(choose mood) = (1)> then
end
```

## Step 3

Broadcast `happy mood`{:class="block3events"} inside the `if then`{:class="block3control"} block.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
if <(choose mood) = (1)> then
+broadcast (happy mood v)
end
```

## Now run your code

Click the **Green Flag** and click on the tree to check that the happy tree appears when `choose mood`{:class="block3variables"} is `1`, and that the stage stays empty when it is `2`.

![The happy tree appears when the variable shows 1.](images/step_5.gif){:width="450px"}
