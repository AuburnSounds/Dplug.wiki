#741
  Behaviour: crash on resize.
  Explanation: Related to CGImageCreate within a mouse handler.
  Seen on: macOS == 10.14 and most likely < 11.0
           daw = Live 10 or 11 I think
           Graillon 2.6 but not 2.7 (no CGImageCreate in 2.6)
  
  Probably DAW and format independent, some formats masks the issue.

  Note: easy way out would be to enable the older rendering if macOS 10.15 detected.
  However, the stack trace goes from mouse handler to resize, which is unclean.

 #806
  Crash with instantiating.
  Seen on: macOS == 11.6 
           daw = Live 10
           Graillon 2.7