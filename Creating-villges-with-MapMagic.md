Here is how do I see a village creation:

I'm taking the demo scene (non-island one) as a basis. I scatter some some rare objects that would be the village centers and increase their radius so that they fill all of the village square:
![](https://forum.unity3d.com/attachments/2-jpg.207820/)

Although it's not shown at the graph, I'd like to recommend you using higher Safe Borders values in Scatter Generator to prevent "cutting" your village with a terrain edge. This value should be comparable with village size, 100 will be okay in this case.

Then I flatten the village land using the Flatten Generator:
![](https://forum.unity3d.com/attachments/3-jpg.207821/)

Now we've got the flat land to place houses, but it's filled with other objects like trees and stones. I remove all of them using the Subtract Generator - it removes all of the Input objects within some distance from Subtrahend ones. And since we've got several objects types each will require it's own subtract generator:
![](https://forum.unity3d.com/attachments/4-jpg.207822/)

I was too lazy to subtract bushes, but they are subtracted the same way the other objects do.

Now I'm going to make "village map". It will be used to scatter houses and to draw village splatmaps. I'm using the Blob Generator to do that - it paints the input objects with round brush stroke:
![](https://forum.unity3d.com/attachments/5-jpg.207823/)

In addition to the Blob setup indicated on screen I'd like to recommend making it a bit more diverse (not a perfect round shape) by adjusting noise parameters: for instance, making noise amount (A) 1 and size (S) 10.

Then I'd like to scatter houses. I'm using the Scatter Generator in Hex Cell mode with big uniformity parameter (up to 1). This places houses in a hexagonal grid, but it will not be noticeable further. Moreover I'm using Clean Up generator to get rid of all the houses that are out of the village Blob, but as I write this I realize that it's better to use Scatter Generator's probability mask instead for that:
![](https://forum.unity3d.com/attachments/6-jpg.207825/)

The next thing I do is randomizing the houses by changing their types and rotations:
![](https://forum.unity3d.com/attachments/7-jpg.207827/)

Now you can notice that the village is filled with a grass - there are no roads or paths between the houses. Firstly I'm going to fill village background texture with some kind of sand (temporary using yellow grass for that and adding it to already existing yellow grass with Blend Generator):
![](https://forum.unity3d.com/attachments/8-jpg.207828/)

And now I'm drawing blobs under the houses with an already mentioned Blob Generator and subtracting those blobs with a Blend:
![](https://forum.unity3d.com/attachments/9-jpg.207829/)

And here is what the village is finally looks like (and it's final graph):
![](https://forum.unity3d.com/attachments/final-jpg.207831/)
![](https://forum.unity3d.com/attachments/final-gif.207830/)

I'm sure that it's not the only way to make a village - you can do some further enhancements with some house randomizer script or third-party tools for making the roads. But I hope that it's a good basis to start with. 