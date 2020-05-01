# General Data Format Overview

This document assumes an understanding of the Class structure of Entities in AIME3. If you are unfamiliar, recommend reading the AIME3 Class Structure wiki page.

Data files, which includes zone, action and player files, follow XML format, though it expects to find the zones arranged a specific way. There are two primary ways MUD data is expressed in the XML file: nodes and attributes. A node is given as:

<blockquote>
&lt;Desc&gt;<br>
This is the location's description. It can be multiple lines and must be terminated with a:  <br>
&lt;/Desc&gt;<br>
</blockquote>

An attribute is a part of a node and each node can have multiple attributes. The following defines an exit in a location:

<blockquote>
&lt;Exit name="west" location="start@thevoid" /&gt;
</blockquote>

This exit node has two attributes, name and location. The name is how the user will use that exit (i.e. "go west") and the location links to an existing entity with the ID "start@thevoid". Notice this node is terminated by a simple slash at the end, letting the parser know this node is complete. If I wanted, I could add flags to the exit as multiple nodes, such as:

<blockquote>
&lt;Exit name="west" location="start@thevoid"&gt;<br>
&lt;Flag name="Hidden" /&gt;<br>
&lt;Flag name="Special" /&gt;<br>
&lt;/Exit&gt;<br>
</blockquote>

The important part to notice is I've removed the / at the end of the Exit node and created a \</Exit> node after my flags. This ensures the flags are encapsulated into the exit definition.

# All Entity Definitions

Entity classes are defined using individual nodes and must have an ID associated with them. This ID is in the form {zone}@{unique_name}. Zone is listed first so that zones will be sorted together in the database. It is important to note that the Entity ID defines what zone it is a part of, not the file it is contained within. I could put three zones into the same file and it would still be three zones in the MUD. 

So a bare-bones Location might be defined as:

<blockquote>
&lt;Location id="start@light" title="The Light"&gt;<br>
&lt;Desc&gt;<br>
The light above is blinding white, accented only by a dark surface beneath your feet. The horizon, split between light and dark, extends as far as the eye can see in all directions. To the west, the light appears to let up slightly. A salty smell drifts in from the east on a gentle breeze.<br>
&lt;/Desc&gt;<br>
&lt;/Location&gt;
</blockquote>

A bare-bones NPC might be defined as:

<blockquote>
&lt;NPC id="start@beluga" visname="Beluga" startloc="start@sea"&gt;<br>
Rest of format TBD<br>
&lt;/NPC&gt;<br>
</blockquote>

All child classes must have the mandatory nodes/attributes of their parent class. They can include the optional nodes/attributes of their parent class.

# Zone Format Class Definitions

## Entity
As part of the Root node:
<blockquote>
<pre>
ID=(attribute, string, mandatory - e.g. "start@thevoid")
</pre>
</blockquote>

## Location
As part of the Root node (in addition to the Entity elements):
<blockquote>
<pre>
Title=(attribute, string, mandatory - e.g. "The Void")<br>
Exit=(node, optional)
   Name=(attribute, string, mandatory - e.g. "east")
   Location=(attribute, string, mandatory - e.g. "start@light")
   Flag=(node, optional)
      Name=(attribute, string, mandatory - e.g. "Hidden")<br>
Desc=(node, string, multi-line, mandatory)
Flag=(node, optional)
   Name=(attribute, string, mandatory - e.g. "Outdoors" for the flag marking a location as outdoors)<br>
</pre>
</blockquote>

<table>
<tr><td>Title</td>
<td>The Title that will appear to the user when they type "look", right before the room description.</td></tr>
<tr><td>Exit</td>
<td>Indicates an exit from the room to another room. The Name field is how the player will refer to the exit when trying to use it. In most cases, this will be one of the cardinal directions and the "go" action will have aliases set up for them (including abbreviations). However, any name can be used--such as "hole" so users can type "go hole". The Location field must link to a valid location ID. Flags include:
<ul>
<li>Hidden - this exit will not show up when a user types "exits".</li>
<li>Special - using this exit will trigger a special attached to the location.</li>
</ul></td></tr>
<tr><td>Desc</td>
<td> The room description that appears to the player when they type "look"</td></tr>
<tr><td>Flag</td>
<td><ul>
<li> Outdoors - Triggers potential specials or effects that only take place on Outdoor locations</li>
<li> Bright - Triggers potential specials or effects that only take place in very bright locations</li>
<li> Death - Entering this room causes death for mortals.</li>
</ul>
</table>

## Static
A static is usually just something in a room that can be examined but not carried. It can have specials attached to it.

As part of the Root node (in addition to the Entity elements):
<blockquote>
<pre>
Desc=(attribute, string, multiline, mandatory - e.g. "The crack in the floor runs across the room in a jagged pattern.")<br>
Flag=(node, optional)
   Name=(attribute, string, mandatory - e.g. "" TBD)<br>
</pre>
</blockquote>

<table>
<tr><td>Desc</td>
<td>The text that will appear when a user examines this static, or similarly for a child class.</td></tr>

# Action Files

All commands that can be executed on the MUD are defined in the <i>actiondir</i> directory as Action objects. This directory is typically set to <i>data/actions</i>. The MUD reads every .xml file in that directory and loads information for all Actions in the mud into a database. Action, as with all mud objects, are a child class of the Entity class. Each action should be part of the "actions" zone, so "look" would have the ID of "actions@look".

### Action Format:

<blockquote>
<pre>
ID=(attribute, string, mandatory - e.g. "actions@look")
ActType=(attribute, string, mandatory - Options: Hardcoded, Script, Trigger)
ParseType=(attribute, string, mandatory - Options: See below)
Format=(attribute, string, mandatory - e.g. "look [at {target}]")
Function=(attribute, string, mandatory for HardCoded ActType)
Flag=(node, optional)
   Name=(attribute, string, mandatory - e.g. NoLookup)
Alias=(node, optional)
   Name=(attribute, string, mandatory - e.g. an alias of "examine" for "look")
</pre>
</blockquote>

### Field description
<table>
<tr><td>ID</td>
<td>the unique ID of this action in the form of {zone}@{unique_name}. The unique_name will be a part of the search when a user types in the command, along with the aliases.</td></tr>
<tr><td>ActType</td>
<td>Indicates if this is a hardcoded action, a script, or a trigger
<ul>
<li>HardCoded - action is associated with a compiled code function. The Function field must be set to a string that is mapped to a function in actions.cpp and actions.h. The mapping table can be found in Action.cpp. </li>
<li>Script - action contains a Python script that is executed when the command is called.</li>
<li>Trigger - action simply triggers specials code on a target </li>
</ul></td></tr>
<tr><td>ParseType</td>
<td>Determines how the command is parsed and passed into the function handler or script.
<ul>
<li> Single - A single command with nothing following it (all following info is ignored)</li>
<li> ActTarg - <action> <target> where target is a single string ID. Target is resolved unless the NoLookup flag is set.</li>
<li> ActTargOptCont - <action> <target> [<preposition> <target2>] - An action with a target and includes an optional preposition and second target. This is useful for commands like "get sword" and "get sword from chest".</li>
<li> Chat - <action> <long string> - All text after action is passed in as a single string </li>
<li> Tell - <action> <target> <long string> - Like chat, but includes a target.</li>
</ul></td></tr>
<tr><td>Format</td>
<td> Simple string to explain the format of the command to the user.</td></tr>
<tr><td>Function</td>
<td> Mapping to a Hard-Coded function (see ActType explanation above)</td></tr>
<tr><td>Flag</td>
<td><ul>
<li> NoLookup - the parser will not attempt to resolve a target, leaving it up to the function or script.</li>
<li> TargetOrg - the parser will only look up Organisms in the MUD (Player or NPC).</li>
<li> TargetLoc - the parser will only allow this action on targets in the Actor's location.</li>
<li> AliasTarget - Aliases can represent the target with parsing formats such as ActTarg. This can be useful for commands such as "go east" and "east", where "east" is an alias that represents the target of the command "go"</li>
</ul></td></tr>
<tr><td>Alias</td>
<td> A set of aliases that can be used in place of the primary action. Alias can be used to prioritize this action when users abbreviate. For instance, you may want "l" to be an alias for "look" instead of "lick", even though "lick" is first alphabetically.</td>
</table>



