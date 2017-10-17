## The Lower Prison exit search algorithm

<ol>
<li>take waypoint</li>
<li>if you can see book icon (trial) right side from waypoint room, layout recognized <b>[A] (exit bottom left)</b></li>
<li>if not, go right side, we only need to go 2 rooms deep straight right (it can be just 1 room, 2 rooms or 1 double room)</li>
<li>if you can see book icon (trial) top direction (offmap) from your current position, layout recognized <b>[B] (exit bottom right)</b></li>
<li>if not, check if there is way top direction from one of our 2 rooms
<ol>
	<li type="1">there is way, follow it, if got dead-end (you can understand it pretty-pretty soon, check pictures below to clarify it), layout recognized <b>[F] (exit bottom center, right side from waypoint)</b></li>
	<li type="1">there is way, follow it, layout recognized <b>[C] (exit top right)</b></li>
</ol>	
</li>
<li>there is no way top direction, go back to waypoint (but you need to remember, which direction you could go from right room, it could be right/right+bottom/bottom), go left direction from waypoint (just 1st room)</li>
<li>if right side way was bottom-direction (only bottom without right-direction) and at the left room we got same way bottom-direction, layout recognized <b>[D] (exit bottom center, left side from waypoint)</b></li>
<li>if right side way was right-direction (only right without bottom-direction) and at the left room (first 2 rooms) we got way top-direction, layout recognized <b>[E] (exit top left)</b></li>
<li>if right side way was right-direction (or both right and bottom) and at the left room there is way bottom (or just dead-end in first left room), layout recognized <b>[C] (exit top right)</b>, go back right side, check pictures with paths to clarify</li>
<li>if right side way was bottom-direction (or both right and bottom) and at the left room we got left-direction or top-direction, layout recognized <b>[F] (exit bottom center, right side from waypoint)</b></li>
<li>well and only very-rare layout left <b>[G] (exit bottom center, but can be accessed from both left and right side)</b>, you should already be allowed to get there just following the algorithm, but to clarify stuff check out pictures with G layout below</li>
</ol>

## The Lower Prison layouts
Click to expand, open images in new tab and zoom if you can't see something.

Basically just all layout types (atleast all I found) from best to worst with paths according to algorithm, sometimes to clarify something I use reference to algorithm steps.
<details>
<summary>Layout [A]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/A/1p.jpg]]
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/A/2p.jpg]]
</details>
<details>
<summary>Layout [B]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/B/1p.jpg]]
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/B/2p.jpg]]
</details>
<details>
<summary>Layout [C]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/C/1p.jpg]]
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/C/2p.jpg]]
</details>
<details>
<summary>Layout [D]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/D/1p.jpg]]
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/D/2p.jpg]]
</details>
<details>
<summary>Layout [E]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/E/1p.jpg]]
</details>
<details>
<summary>Layout [F]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/F/1p.jpg]]
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/F/2p.jpg]]
</details>
<details>
<summary>Layout [G]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/G/1p.jpg]]
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/G/2p.jpg]]
</details>

