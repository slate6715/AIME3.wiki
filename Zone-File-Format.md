# General Zone Format Overview

This document assumes an understanding of the Class structure of Entities in AIME3. If you are unfamiliar, recommend reading the AIME3 Class Structure wiki page.

Zone files follow XML format, though it expects to find the zones arranged a specific way. There are two primary ways MUD data is expressed in the XML file: nodes and attributes. A node is given as:

<blockquote>
&lt;Desc&gt;&lt;br&gt;<br>
This is the location's description. It can be multiple lines and must be terminated with a:  <br>
&lt;/Desc&gt;&lt;br&gt;
</blockquote>

An attribute is a part of a node and each node can have multiple attributes. The following defines an exit in a location:

<blockquote>
&lt;Exit name="west" location="start@thevoid" /&gt;
</blockquote>

This exit node has two attributes, name and location. The name is how the user will use that exit (i.e. "go west") and the location links to an existing entity with the ID "start@thevoid". Notice this node is terminated by a simple slash at the end, letting the parser know this node is complete. If I wanted, I could add flags to the exit as multiple nodes, such as:

<blockquote>
&lt;Exit name="west" location="start@thevoid"&gt;<br>
&lt;Flag name="Hidden"&gt;<br>
&lt;Flag name="Special"&gt;<br>
&lt;/Exit&gt;<br>
</blockquote>

The important part to notice is I've removed the / at the end of the Exit node and created a \</Exit> node after my flags. This ensures the flags are encapsulated into the exit definition.

# Entity definitions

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

## Zone Format Class Definitions

### Entity
As part of the Root node:
<blockquote>
<pre>
ID=(attribute, string, mandatory - e.g. "start@thevoid")
</pre>
</blockquote>

### Location
As part of the Root node (in addition to the Entity elements):
<blockquote>
<pre>
Title=(attribute, string, mandatory - e.g. "The Void")<br>
Exit=(node, optional)
   Name=(attribute, string, mandatory - e.g. "east")
   Location=(attribute, string, mandatory - e.g. "start@light")
   Flag=(node, optional)
      Name=(attribute, string, mandatory - e.g. "Hidden")<br>
Flag=(node, optional)
   Name=(attribute, string, mandatory - e.g. "Outdoors" for the flag marking a location as outdoors)<br>
Desc=(node, string, multi-line, mandatory)
</pre>
</blockquote>

