This document assumes an understanding of the Class structure of Entities in AIME3. If you are unfamiliar, recommend reading the AIME3 Class Structure wiki page.

Zone files follow XML format, though it expects to find the zones arranged a specific way. There are two primary ways MUD data is expressed in the XML file: nodes and attributes. A node is given as:

<Desc>
This is the location's description. It can be multiple lines and must be terminated with a:
</Desc>

An attribute is a part of a node and each node can have multiple attributes. The following defines an exit in a location:

<Exit name="west" location="start@thevoid" />

This exit node has two attributes, name and location. The name is how the user will use that exit (i.e. "go west") and the location links to an existing entity with the ID "start@thevoid". Notice this node is terminated by a simple slash at the end, letting the parser know this node is complete. If I wanted, I could add flags to the exit as multiple nodes, such as:

<Exit name="west" location="start@thevoid">
<Flag name="Hidden">
<Flag name="Special">
</Exit>

