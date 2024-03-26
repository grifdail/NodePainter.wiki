In this tutorial, we're gonna be making this simple sketch.



Let's start by creating a new sketch.

![image](https://github.com/grifdail/NodePainter/assets/1630194/22dec6e9-653e-4e9e-96e8-c6d3098fa66c)

This sketch mostly involve the repetition of the same patern, so were gonna use the `For` node. The `For` node let us repeat the instruction after it multiple time. We're also gonna want so circle so let's add a `Draw Circle` node too. Let's give it some default color too so that we can see it on our white background.

![image](https://github.com/grifdail/NodePainter/assets/1630194/faba09fc-4c2b-407e-a9bb-bcb848fa6154)

Next we know our circle to move in circle. One easy way to achieve that is throught the `Vector from angle` node which will return a vector based on an angle and a distance to the center. 

![image](https://github.com/grifdail/NodePainter/assets/1630194/5f2d945d-d049-438c-b704-6be7c49af6e4)

But you'll notice if you try to play now, that  the circle is on the very top of the canvas and not where we expect it to be.

![image](https://github.com/grifdail/NodePainter/assets/1630194/62505782-1bba-4f6b-8abc-3b3c2f177a8e)

That because, in 2d, the coordinate [0,0] is the top left of the canvas and the `Vector from angle` node return a vector centered on those coordinate. We can easily fix that by adding an `Add node` in Vector Mode. We'll set the center to be [200, 200] as that's the center of our 400x400 canvas.

![image](https://github.com/grifdail/NodePainter/assets/1630194/d7df773b-3205-447a-8f4a-48bd7eb6e7b0)
![image](https://github.com/grifdail/NodePainter/assets/1630194/34b99d3d-6216-424d-bb64-f6c9c0176240)

You may also notice that, despite using a `For` node, we can only see one circle. That's because they'll are all draw at the exact same place. Let's try using the `index` port of the `Fort` node to influence the position of the circle.

![image](https://github.com/grifdail/NodePainter/assets/1630194/e864743d-016b-4e8d-841c-35be0b990f3a)

That's a bit better, but they're still too close together. We'll use a M`Multiply` node to change that.

![image](https://github.com/grifdail/NodePainter/assets/1630194/33a52331-530d-44f0-93b7-d8daf658bb3d)

Good. Now we need some movement. They are several node we could use but the most common is `Progress`. Progress can be set up with a duration and it will then out a number going from 0 to 1 before looping back to 0. It's perfect to create looping effect like we want here ! 
We could link to output of the `Progress` node to the `angle` port of the `Vector from angle` node but remember that Node Painter use Radian therefore we need to multiply it by 2 * pi (tau) first to represent a full rotation. In a `Multiply` node we can just input `tau` in the number field and it will automaticaly be changed to the right value.

![image](https://github.com/grifdail/NodePainter/assets/1630194/3bb45a63-3356-4dbb-ae87-6a944c8bf08f)


![sketch-np-1711492527458](https://github.com/grifdail/NodePainter/assets/1630194/f35a4ff4-370c-470a-85f3-f34c20b79cf3)


Now this animation is a bit too linear. We can introduce an `Easing` node to fix that. `Easing` let us pick an easing function to "shape" our progress. You can see some examples [here](https://easings.net/) . Here i've pick "InOutQuart" so that we start slowly, accelerate in the middle that slow down again toward the end. It even feel like we stop.


![image](https://github.com/grifdail/NodePainter/assets/1630194/96e4b74d-2e8f-4f49-87ef-563227211c26)
![sketch-np-1711493786785](https://github.com/grifdail/NodePainter/assets/1630194/ab3e2910-1087-4e4c-8c5d-0373ed5655e6)

Next Let's take care of the color. We want the color of each circle to be random but not fully random. We still want to restrict them to "some" color.
We'll use three nodes: `Gradient`, `Sample from Gradient` and `Random` that we will connect to the `color` port of the `Draw circle` node.

`Gradient`

![image](https://github.com/grifdail/NodePainter/assets/1630194/271dbaac-ed94-4b99-a323-27090769d821)


