Welcome to the Unix-and-Shell-program wiki!NAME
       ip - show / manipulate routing, network devices, interfaces and tunnels

SYNOPSIS
       ip [ OPTIONS ] OBJECT { COMMAND | help }

       ip [ -force ] -batch filename


Options:

	 -M     shortcut for -family mpls.

       -0     shortcut for -family link.

       -o, -oneline
              output each record on a single line, replacing line feeds 			with
              the '\' character. This is convenient when you want to 			count
              records with wc(1) or to grep(1) the output.

       -r, -resolve
              use the system's name resolver to print DNS names instead 			of
              host addresses.

       -n, -netns <NETNS>
              switches ip to the specified network namespace NETNS.  		Actually
              it just simplifies executing of:

              ip netns exec NETNS ip [ OPTIONS ] OBJECT { COMMAND | help 					}

              to

              ip -n[etns] NETNS [ OPTIONS ] OBJECT { COMMAND | help }


