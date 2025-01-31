<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h1><strong>Procedural Generation System for Tower Floors</strong></h1>
<h2><strong>Overview</strong></h2>
<p>The <strong>procedural generation system</strong> is responsible for dynamically creating tower floors with random layouts, walls, stairs, and rooms while ensuring proper <strong>player and merchant spawn locations</strong>. This system is designed to be <strong>scalable</strong> and <strong>modifiable</strong>, allowing for the addition of new features such as <strong>room furnishings, enemy placements, and interactive elements</strong>.</p>
<hr>
<h2><strong>System Components</strong></h2>
<p>The system consists of the following major components:</p>
<h3>🔹 <strong>1. Master Level Manager (<code inline="">MasterLevelManager.cs</code>)</strong></h3>
<ul>
<li>Controls <strong>floor generation</strong> and manages multiple floors.</li>
<li>Stores <strong>floor data</strong> to allow persistence.</li>
<li>Moves <strong>player and merchant</strong> instead of instantiating duplicates.</li>
<li>Ensures floors are only generated when needed.</li>
</ul>
<h3>🔹 <strong>2. Floor Generator (<code inline="">FloorGenerator.cs</code>)</strong></h3>
<ul>
<li>Handles <strong>tilemap-based</strong> floor generation.</li>
<li>Randomly determines <strong>floor size</strong>, <strong>walls</strong>, <strong>stairs</strong>, and <strong>rooms</strong>.</li>
<li>Prevents <strong>overlapping rooms</strong> and ensures <strong>valid door placement</strong>.</li>
<li>Assigns <strong>spawn points</strong> for the player and merchant.</li>
</ul>
<h3>🔹 <strong>3. Floor Data (<code inline="">FloorData.cs</code>)</strong></h3>
<ul>
<li>Stores information about a generated floor, including:
<ul>
<li><strong>Player and merchant spawn locations</strong></li>
<li><strong>Stairs, room doors, and chests positions</strong></li>
<li><strong>Future expansion: traps, NPCs, interactables</strong></li>
</ul>
</li>
</ul>
<h3>🔹 <strong>4. Floor Configuration (<code inline="">FloorConfig.cs</code>)</strong></h3>
<ul>
<li>Defines procedural generation settings, including:
<ul>
<li><strong>Minimum and maximum floor size</strong></li>
<li><strong>Use of corner walls</strong></li>
<li><strong>Number of stairs</strong></li>
<li><strong>Room generation settings</strong></li>
</ul>
</li>
</ul>
<hr>
<h2><strong>Generation Process</strong></h2>
<h3><strong>Step 1: Floor Creation</strong></h3>
<ol>
<li>The <strong>floor size</strong> is randomized between <code inline="">minWidth</code> and <code inline="">maxWidth</code>, <code inline="">minHeight</code> and <code inline="">maxHeight</code> using <code inline="">RandomSeed.GetRandomInt()</code>.</li>
<li>The <strong>tilemap is cleared</strong> to remove previous floor data.</li>
<li>The <strong>floor area</strong> is filled with <code inline="">floorTile</code>.</li>
</ol>
<h3><strong>Step 2: Wall and Perimeter Placement</strong></h3>
<ol>
<li>Walls are placed around the <strong>floor perimeter</strong>.</li>
<li>If <code inline="">useCornerWalls</code> is enabled, <strong>corner tiles</strong> are placed.</li>
</ol>
<h3><strong>Step 3: Stairs Placement</strong></h3>
<ol>
<li>A <strong>random number</strong> of stairs (configurable) are placed.</li>
<li>The system ensures stairs <strong>do not overlap walls</strong>.</li>
<li>All stair locations are stored in <code inline="">_placedStairs</code> for <strong>player spawn logic</strong>.</li>
</ol>
<h3><strong>Step 4: Player &amp; Merchant Spawn Handling</strong></h3>
<h4>🔹 <strong>First Floor:</strong></h4>
<ul>
<li>A <strong>door tile</strong> is placed at <code inline="">(-1,0)</code>.</li>
<li>The <strong>player spawns at (0.5, 0.5)</strong>.</li>
<li>The <strong>merchant spawns at (3.5, 0.5)</strong>.</li>
</ul>
<h4>🔹 <strong>Subsequent Floors:</strong></h4>
<ul>
<li>The <strong>player spawns near a stair</strong> (right first, then left if needed).</li>
<li>If no valid tile is found, they spawn <strong>directly on the stairs</strong>.</li>
</ul>
<h3><strong>Step 5: Room Generation</strong></h3>
<ol>
<li>The system determines how many <strong>rooms</strong> to generate (<code inline="">numRooms = (width + height) / 32</code>).</li>
<li>Ensures <strong>rooms do not overlap</strong> by tracking <code inline="">usedTiles</code>.</li>
<li>Each room has:
<ul>
<li><strong>Walls</strong> and optional <strong>corner tiles</strong>.</li>
<li>A <strong>door</strong>, randomly placed along one of the room’s walls.</li>
<li>A <strong>chest</strong>, placed inside the room.</li>
</ul>
</li>
</ol>
<h3><strong>Step 6: Returning Floor Data</strong></h3>
<ul>
<li>The system returns a <code inline="">FloorData</code> object with:
<ul>
<li>Player &amp; merchant spawn points</li>
<li>Stairs, doors, and chest locations</li>
<li>Room structure data</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>Key Features &amp; Expandability</strong></h2>
<h3>✅ <strong>Current Features</strong></h3>
<p>✔ Tilemap-based procedural generation<br>
✔ Randomized floor dimensions<br>
✔ Walls, corners, and stairs placement<br>
✔ Room placement with anti-overlap checks<br>
✔ Player &amp; merchant spawn handling</p>
<h3>🔄 <strong>Future Expansions</strong></h3>
<p>🔸 <strong>Furnishings</strong>: Wall lamps, tables, decorations<br>
🔸 <strong>Enemies</strong>: Procedural enemy spawning &amp; difficulty scaling<br>
🔸 <strong>Interactive Elements</strong>: Traps, buttons, secrets<br>
🔸 <strong>Multi-Floor Persistence</strong>: Saving/loading generated floors dynamically</p>
<hr>
<h2><strong>Troubleshooting</strong></h2>

Issue | Possible Cause | Solution
-- | -- | --
No rooms appear | Floor is too small, or rooms collide | Increase minWidth and minHeight
Player spawns inside a wall | No valid space next to stairs | Increase floor size or stair count
Stairs overlap walls | Random placement collides | Add collision checks before placing stairs
Game runs slowly | Large floors take time to generate | Optimize GenerateRooms with spatial partitioning

</body>
</html>