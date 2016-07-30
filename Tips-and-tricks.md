* [Using the in-built STAR file Python parser](#TnT-1)

<a name="TnT-1"></a>
### Using the in-built STAR file Python parser
The packages includes PyRelion, a Python parser for RELION-style STAR files. This example shows how to use the parser from Scipion and how to copy one column to another column (here GroupNumber is copied to GroupName).

Launch Python from Scipion (or use system's default python instead and make sure PyRelion is in PYTHONPATH):

    scipion python

The type the following commands in the Python command prompt:

    from pyrelion import MetaData
    md = MetaData("input.star")
    for particle in md:
         particle.rlnGroupName = particle.rlnGroupNumber
    md.addLabels('rlnGroupName')
    md.write("groups.star")

Instead of using the command prompt, you may want to create a script for running it later:

    gedit add_group.py

And then add the following commands (the only difference is the first line):

    #!/usr/bin/env python

    from pyrelion import MetaData
    md = MetaData("input.star")
    for particle in md:
         particle.rlnGroupName = particle.rlnGroupNumber
    md.addLabels('rlnGroupName')
    md.write("groups.star")

Make the script executable:

    chmod 755 add_group.py

And then run it:

    scipion run ./add_group.py

