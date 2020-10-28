# Limitations
## Number of procedures
For every procedure name in the database, the viewer creates its color and icon image. 
However, Windows limits the number of Windows' Graphics Device Interface (GDI) objects is limited to 10,000 per process and 32,000 per desktop.
See:
* https://stackoverflow.com/questions/9723470/whats-the-upper-limit-on-gdi-objects-for-one-process-in-windows-7 
* https://techcommunity.microsoft.com/t5/windows-blog-archive/pushing-the-limits-of-windows-user-and-gdi-objects-8211-part-1/ba-p/723881

If the number of procedures exceeds 5,000, we'll encounter "no more handles" exception on Windows, and the OS may crash.
This problem doesn't occur on other operating systems like macOS and Linux GTK.