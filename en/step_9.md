## Change a sad costume

A second costume gives the sad tree something to animate with.

![sad tree sprite](images/sad-tree-sprite.png){:width="100px"}

## Step 1

Click on the **sad tree sprite**, then open the **Costumes** tab.

## Step 2

Right-click sad mood and choose **duplicate**.

## Step 3

Select sad mood2.

Use the **Reshape** tool to select the blue trunk.

![The Reshape tool with the trunk selected.](images/reshape-tool.png){:width="450px"}

## Step 4

Drag a point at the bottom of the trunk to make one root longer.

Keep the top of the trunk where it is.

![A root point dragged downwards.](images/longer-root.png){:width="450px"}

> [!TIP]
>
> If you cannot select the trunk on its own, use **Select** and **Ungroup** first.

## Step 5

Open the **Code** tab.

Start the sad tree on sad mood.

```blocks3
when green flag clicked
hide
+switch costume to (sad mood v)
```

## Step 6

Switch to sad mood2 when the sad tree appears.

```blocks3
when I receive [sad mood v]
show
+switch costume to (sad mood2 v)
```

## Now run your code

Click the **Green Flag** and click on the tree until the sad tree appears, then check that it uses your changed costume.

![The sad tree appears using its second costume.](images/step_9.png){:width="450px"}
