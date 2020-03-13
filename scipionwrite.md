
Writes any model (either atomic struct or 3D map) to disk, creates the corresponding object and save the session that may be recovered with **scipionrs**

### Syntax

   **scipionWrite(model #id.subid refModel=#id.subid prefix**

where:

* #id.subid are the chimeral model id and subid (e.g.  #2.1)
* model is the model to be saved
* refmodel is the reference system of coordinates used to save the model (another model)
* prefix is a user define string that will be prepend to the output filename

example

1.    scipionwrite #2.1 refmodel #0 prefix dnab
1.    scipionwrite #2.1 
1.    scipionwrite #2

[go to command list](https://github.com/scipion-em/scipion-em-chimera/wiki)