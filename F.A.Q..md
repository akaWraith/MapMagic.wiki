### I cannot pin a terrain. When I click "Pin" button nothing happens.
Try resetting Unity layout.

### I'm getting "Lod "GROUP < 0X7FFF" errors" in a playmode. Why?
You've encountered one of the Unity limitations: there could not be more than 32K objects with LODs. It's not the matter of MapMagic in general, you have to use less loded objects or disable LODGroup components. Personally I got rid of this by disabling LODGroups for the objects that are far from the camera. I used a coroutine to process only several objects per frame to avoid hiccups.﻿
It seems that Unity has fixed this issue in 5.6, or increased the number of possible LOD Groups.

### Is there any way to use navmesh or backed pathfinding on a dynamic terrains?
It's better not to use anything baked on a dynamic terrain: not a lightmap nor a navmesh. A dynamic pathfinding should be used instead, using waypoint navigation, collision detection and steering behaviors. An open terrain is not a maze, so in most cases it will be enough.
Apex Path boasts dynamic pathfinding, but I have not tested it. Some users claim that they are using Apex Path alongside MapMagic with great results. (end of page 7)
However, for pinned terrains that can have some complex POI like villages or cities a manual navmesh could be created with the standard tools.

### How to incline objects along terrain?
Since v1.8 the easiest way to incline objects is to check "Incline" toggle in Object Output layer. But in case you are going to make something special (like incline all objects 90 degrees aside to fix 3DS Max export coordinates) here is the standard incline code:
````
    using UnityEngine;
     
    namespace MapMagic
    {
        [ExecuteInEditMode]
        public class AlignToNormal : MonoBehaviour
        {
            public void OnEnable ()
            {
                MapMagic.OnApply -= Align; //just in case it was not called on disable
                MapMagic.OnApply += Align;
            }
     
            public void OnDisable ()
            {
                MapMagic.OnApply -= Align;
            }
     
            public void Align (Terrain terrain, object obj)
            {
                TransformPool.InstanceDraft[][] tfmTypeInstances = obj as TransformPool.InstanceDraft[][];
                if (tfmTypeInstances == null) return; //in case it is height/splat/grass/forest apply
     
                for (int t=0; t<tfmTypeInstances.Length; t++)
                {
                    TransformPool.InstanceDraft[] tfmInstances = tfmTypeInstances[t];
     
                    //there could be a check if an object of this type should be rotated
                 
                    for (int i=0; i<tfmInstances.Length; i++)
                    {
                        TransformPool.InstanceDraft tfmInstance = tfmInstances[i];
                     
                        Vector3 terrainNormal = terrain.terrainData.GetInterpolatedNormal(
                            tfmInstance.pos.x/terrain.terrainData.size.x,
                            tfmInstance.pos.z/terrain.terrainData.size.z);
                        Vector3 sideVector = Vector3.Cross(terrainNormal, tfmInstance.rotation*Vector3.forward);
                        Vector3 frontVector = Vector3.Cross(sideVector, terrainNormal);
     
                        tfmInstance.rotation = Quaternion.LookRotation(frontVector, terrainNormal);
                        tfmInstances[i] = tfmInstance; //saving struct to array
                    }
                }
            }
        }
    }
````
![Inclined pines](https://forum.unity3d.com/attachments/untitled-1-jpg.185606/)

Add the script anywhere in scene - for instance, to Map Magic object. Actually you can do almost anything with such a scripts.

### Are there any plans to implement a floating origin solution that periodically re-positions all of the world in center coordinates?
Floating point solution will be implemented in version 1.8. 

Currently there are plenty solutions on the Internet, and there are free ones among them. You can take a look at this script (http://wiki.unity3d.com/index.php?title=Floating_Origin). Shortly it moves camera and all of the objects to world origin when camera is out of some threshold distance (while most of the code deals with particles and collision to avoid related bugs). Map Magic object could be moved to any position at any time, no matter if the terrains are generating or not. I've even experimented with static camera, moving terrain instead in demo scene - and it is still works.

### How can you export terrain data?
You can export terrain data to asset file using this editor function:
````
        void ExportTerrainData (Terrain terrain)
        {
            if (!export) return;
            export = false;
     
            string path= UnityEditor.EditorUtility.SaveFilePanel(
                "Save Terrain as Unity Asset",
                "Assets",
                "ExportedTerrain.asset",
                "asset");
            if (path!=null && path.Length!=0)
            {
                path = path.Replace(Application.dataPath, "Assets");
     
                Terrain terrain = GetComponent<Terrain>();
                float[,,] splats = terrain.terrainData.GetAlphamaps(0,0,terrain.terrainData.alphamapResolution, terrain.terrainData.alphamapResolution);
     
                UnityEditor.AssetDatabase.CreateAsset(terrain.terrainData, path);
                terrain.terrainData.SetAlphamaps(0,0,splats);
                UnityEditor.AssetDatabase.SaveAssets();
            }
        }
````
Note that somehow just exporting with CreateAsset removes splat map information, but this code has already a workaround for that. A ready script could be found here.

This script downloaded here: https://www.dropbox.com/s/tnb3v1s6r5h1ss0/ExportTerrainData.cs?dl=0 

Just assign it to the terrain object and press "export" - it works like a button.

### I have never been able to get that "preview" option working
Click the blue circle, not the generator itself. Note that MapMagic object has to be selected to display preview gizmos.

### I've got this warning when using custom grass detail mesh or high grass density without a mask, and the grass does not appear in some "stripped" areas:
````
The combined number of detail object vertices in one single patch is exceeding the limit (65k). Try decreasing detail density or detail resolution per patch.
UnityEditor.DockArea:OnGUI()
````
The combined grass mesh is too complicated: you have to split it. Decrease Patch Res value parameter in Grass Output. If it is already 8 try to simplify your grass mesh or reduce grass density.


### How to set random seed each time the game starts?
You can use mapMagic.ForceGenerate method - it will make terrain re-generate after seed change:
````
mm.seed = newSeed;
mm.ForceGenerate();
````

Or you can start with a disabled mapMagic object, and enable it once the seed is set in your script's Start method:
````
void Start()
{
mm.seed = newSeed;
mm.enabled=true;
}
````
Personally, I prefer the second approach since it works both in multithreading and non-multithreading mode: it does not start unneeded old-seed generate on scene start that will be erased with ForceGenerate.

If you are going to change only generator of one type (for example, the noise seed):
````
foreach (MapMagic.NoiseGenerator1 noiseGen in mapMagic.gens.GeneratorsOfType<MapMagic.NoiseGenerator1>())
````

Note that there should not be pinned terrains in the scene - since they have an initial seed value they will not match the new terrains created with the new seed.

### Is there any way for custom generator to get neighbour chunk information?
No. It's one of MMWG's concepts: chunks are independent. Nor they get any data from a neighbor chunk, neither they send it. Otherwise each chunk will require all of the neightbour chunks to generate, and they will require all of their neigbours to be generated, and so on up to infinity.

### I'm using Forest generator with a grass mask. I have trees in the sea, but the grass preview shows that I shouldn’t have. Any idea?
Forest generator can create new trees, but it does not remove them - this also applies to initial seedlings. To remove them connect grass mask to scatter's probability input.

### How to use RTP 8-layers mode?
You need to switch RTP to 8-layer manually using _RTP_LODmanager: RTP features first pass -> 8 LAYERS in first pass. 

### Simple Form with a Stamp does not work on multiple terrains.
I guess that the problem is in the Simple Form wrap mode. Set it to "tile" to use on multiple terrains.

### Is there any way to export terrain as model?
Actually it's a subject for a whole new plugin, like this one: Terrain To Mesh (https://www.assetstore.unity3d.com/en/#!/content/47276).
However, there is a way to export terrain into 3D editor without a plugin - since MM generates the standard terrains their heightmap could be exported using the "Export Raw" button in the terrain's settings tab. This heightmap could be could be applied to the plane with displace modifier.
But terrain data could be exported as a standard Unity terrain using this script: https://www.dropbox.com/s/tnb3v1s6r5h1ss0/ExportTerrainData.cs?dl=0
Place it anywhere inside Assets folder, assign it to terrain and check "Export" (it works like a button).

### Why do you use multithreading instead of GPU?
I'd like to mention that not everything that run on GPU is automatically fast. I've made some experiments with the compute shaders and found out that it could be accelerated only with a flexibility loss - for instance, have to give up using multiple output connections. The reason I prefer multithreading to GPU calculations is that it fits dynamically generated infinite terrain better. GPU generating usually looks great in the editor, but in playmode, when GPU load is usually 100% it can squeeze graphics calculations and produce a some lag. While in most cases the processor cores are not so loaded (maybe except the main unity thread), which allows to use them almost unnoticeable.

MapMagic uses multithreading instead, calculating all of the generators asynchronously in a several separate threads, and just applies final the result in a main thread. Calculating terrain is mostly fast (dozens milliseconds per generator per thread) except some generators like erosion, which can take up to several seconds. All the generating runs in a background and creates no lag in game. 

### Is there any way to create villages using MM?

### How to remove objects below certain level?

### Where I can find third party generators?
https://forum.unity3d.com/threads/map-magic-world-generator-a-node-based-procedural-and-infinite-game-map-tool.390920/page-23#post-2909268

### How to change the dynamic generator linking from the code?
https://forum.unity3d.com/threads/map-magic-world-generator-a-node-based-procedural-and-infinite-game-map-tool.390920/page-20#post-2859860

