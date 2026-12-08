## Animate roots

Paint costumes with longer roots, then animate the sad tree through them.

![sad tree sprite](images/sad-tree-sprite.png){:width="100px"}

You're still working on the **sad tree sprite**.

## Step 1

Open the **Costumes** tab.

## Step 2

Right-click `sad mood1`{:class="block3looks"} and choose **duplicate**.

![Duplicating the sad mood1 costume.](images/duplicate-sadtree.gif){:width="450px"}

## Step 3

Click the **Fill** drop-down, then use the eyedropper to pick the blue colour of the tree.

![The blue colour of the tree selected.](images/select-blue.gif){:width="450px"}

## Step 4

Use the **Brush** tool to draw small roots.

![Small roots drawn with the Brush tool.](images/draw-roots.gif){:width="450px"}

> [!TIP]
>
> Use the zoom buttons at the bottom right of the paint editor to work close up on the roots.
>
> ![The zoom buttons in the paint editor.](images/zoomtool.png){:width="250px"}

## Step 5

Duplicate `sad mood2`{:class="block3looks"}, then make the roots a little longer again.

Repeat this until you are happy with the animation.

![Sad tree costumes with longer and longer roots.](images/sad-mood-costumes.png){:width="250px"}

## Step 6

Open the **Code** tab.

![The Code tab in Scratch.](images/code-tab.png){:width="450px"}

## Step 7

Start from the first costume, then change costume `10`{:class="block3control"} times with a short wait each time.

```blocks3
when I receive [sad mood v]
show
+switch costume to (sad mood1 v)
+repeat (10)
next costume
wait (0.2) seconds
+end
```

## Now run your code

Click the **Green Flag** and click on the tree until the sad tree appears, then check that its roots grow.

![The sad tree's roots grow longer.](images/step_9.gif){:width="450px"}
