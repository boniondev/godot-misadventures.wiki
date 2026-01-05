A test to compare threaded and unthreaded pathfinding.

Both scenes generate a pattern of obstacles and chasers (using a seed) that will pathfind towards the target, which will teleport around.<br/>
The scene intentionally generates an exorbitant amount of chasers that all pathfind individually, in order to cause reduction in performances to compare threaded and unthreaded against each other.

Testing revealed that threaded pathfinding can indeed improve performance significantly, but only under certain circumstances.<br/>
The following are screenshots of the Godot profiler for FPS:<br/>

Unthreaded<br/>
<img width="924" height="209" alt="unthreaded" src="https://github.com/user-attachments/assets/6fa70981-43fd-4f19-a6d8-42c9f7187bff" /><br/>
Threaded<br/>
<img width="925" height="209" alt="threaded" src="https://github.com/user-attachments/assets/236b55d3-13c8-4e10-b36a-a5705b9fb993" /><br/>

In the middle of the graph of the unthreaded test, you can see at some point the single thread got overwhelmed and resulted in a very big drop if frames, while in the threaded test, the spikes stayed mostly the same, but at the same time, sudden, short bursts of calculation demand have deeper spikes than the unthreaded.<br/>

The takeaway from this is that threads are useful for constant heavy operations, while short demands are best left unthreaded<br/>
Still, I generally recommend threading pathfinding. This test was intentionally done with a large number of navigation agents and obstacles to stress test, and does not necessarily represent actual scenarios.<br/>
Testing was done with 12th Gen Intel® Core™ i5-12400F. The same test can be recreated with the seed that is shipped inside the scene. If you want to test it on your own, remember to change both the threaded and unthreaded seeds to get the same result.