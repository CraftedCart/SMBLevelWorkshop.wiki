### It won't launch! `NoClassDefFoundError`
```
Exception: java.lang.NoClassDefFoundError thrown from the UncaughtExceptionHandler in thread "main"
```
- If you get this crash report, copy your natives into the same folder as the .jar and launch from within the folder (Read the `README.md` file for where to find and copy natives from)
- If that doesn't work, set `java.library.path` when launching (`java -Djava.library.path="path/to/natives" -jar path/to/jar`)

### My mesh is there, but it's some kind of triangulated mess...

Make sure you triangulate your mesh before exporting it  
Eg: In Blender - In the export OBJ dialog, check triangulate faces in the bottom right

### Why have all of the buttons disappeared?

You pressed F1. Press F1 again.