The packages includes PyRelion, a Python parser for RELION-style STAR files. This example shows how to use the parser from Scipion and how to copy one column to another column (here GroupNumber is copied to GroupName).

Launch Python from Scipion (or use system's default python instead and make sure PyRelion is in PYTHONPATH):
<code>scipion python</code>

The type the following commands in the Python command prompt:

<code>  
>>> from pyrelion import MetaData
>>> md = MetaData("input.star")
>>> for particle in md:
...     particle.rlnGroupName = particle.rlnGroupNumber
>>> md.addLabels('rlnGroupName')
>>> md.write("groups.star")
</code>