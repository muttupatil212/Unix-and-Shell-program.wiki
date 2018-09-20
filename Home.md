# **COMMAND IP**
       ip - show / manipulate routing, network devices, interfaces and tunnels

## SYNOPSIS
       ip [ OPTIONS ] OBJECT { COMMAND | help }

       ip [ -force ] -batch filename
OBJECT:=,{link |address|route|rule|neigh| ntable | tunnel | tuntap | maddress | mroute | mrule | monitor | xfrm | nets | 12tp | tcp_metrics}

OPTIONS:={-V[ersion] | -h[uman-readable] | -s[tatistucs] | -r[esolve] | -f[amily] { inet | inet6 | ipx | dnet | link} |

# **Options:**

### M  
         shortcut for -family mpls.
![](https://preview.ibb.co/etDEXK/IMG_20180920_225012865.jpg)
     
###O
    

Shortcut for -family link.
![](https://preview.ibb.co/h5mq6e/IMG_20180920_225435123.jpg)

###0


 Output each record on a single line, replacing line feeds with the '\' character. This is convenient when you want
              to count records with wc(1) or to grep(1) the output.
![](https://preview.ibb.co/iEek6e/IMG_20180920_230041118.jpg)

###r

  Use the system's name resolver to print DNS names instead        
			      of host addresses.
![](https://preview.ibb.co/gbsYsK/IMG_20180920_230308515.jpg)

      
###n
              switches ip to the specified network namespace NETNS.Actually it just simplifies executing of:

              ip netns exec NETNS ip [ OPTIONS ] OBJECT { COMMAND | help 					}

              to

              ip -n[etns] NETNS [ OPTIONS ] OBJECT { COMMAND | help }




