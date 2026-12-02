## Change a happy costume

A second costume gives the happy tree something to animate with.

![happy tree sprite](images/happy-tree-sprite.png){:width="100px"}

## Step 1

Click on the **happy tree sprite**, then open the **Costumes** tab.

![The Costumes tab in Scratch.](images/costumes-tab.png){:width="450px"}

## Step 2

Right-click costume1 and choose **duplicate**.

![The costume menu with duplicate selected.](images/duplicate-costume.png){:width="250px"}

## Step 3

Select costume2.

Use the **Select** tool to move one coloured spiral a small amount.

Keep the trunk where it is.

![One spiral moved a small amount in costume2.](images/move-spiral.png){:width="450px"}

> [!TIP]
>
> If the whole drawing is selected, click **Ungroup** to select a smaller part of it.

## Step 4

Open the **Code** tab.

Start the happy tree on costume1.

```blocks3
when green flag clicked
hide
+switch costume to (costume1 v)
```

## Step 5

Switch to costume2 when the happy tree appears.

```blocks3
when I receive [happy mood v]
show
+switch costume to (costume2 v)
```

## Now run your code

Click the **Green Flag** and click on the tree until the happy tree appears, then check that it uses your changed costume.

![The happy tree appears using the second costume.](images/step_7.png){:width="450px"}
