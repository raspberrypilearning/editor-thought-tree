## Animate the happy tree

The happy tree changes through its costumes, then goes back to the first one.

![happy tree sprite](images/happy-tree-sprite.png){:width="100px"}

You're still working on the **happy tree sprite**.

## Step 1

Open the **Code** tab.

![The Code tab in Scratch.](images/code-tab.png){:width="450px"}

## Step 2

Start the happy tree on happy tree1.

```blocks3
when green flag clicked
hide
+switch costume to (happy tree1 v)
```

## Step 3

Change costume five times, with a short wait each time.

```blocks3
when I receive [happy mood v]
show
+repeat (5)
next costume
wait (0.5) seconds
+end
```

## Step 4

Wait `1` second after the loop, then go back to happy tree1.

```blocks3
when I receive [happy mood v]
show
repeat (5)
next costume
wait (0.5) seconds
end
+wait (1) seconds
+switch costume to (happy tree1 v)
```

## Now run your code

Click the **Green Flag** and click on the tree to check that the happy tree changes through its costumes, then shows happy tree1 again.

![The happy tree changes through its six costumes.](images/step_4.gif){:width="450px"}

> [!TIP]
>
> There are six costumes.
>
> Five changes take the animation from the first costume to the last one.
