# UAV-VeinsLeon

This repo is or the UAV use case based on Veins Leon 
Here the one user, UAV is flying at the height of 60 m ideally or 100 m at max.
It is i LOS condition with the 5G terrestrial BS and when the signal quality weekens it connects to the NTN satellite network 

The channel model follows 38.901 and 38.811 NTN network requirements. 
A. Path Loss (PL) ModelThe 3GPP model for an Urban Macro (UMa-AV) or Rural Macro (RMa-AV) scenario uses the 3D distance $d_{3D}$ and the UAV height $h_{UT}$.$$PL_{UAV} = \begin{cases} PL_{LOS} & \text{with probability } P_{LOS}(h_{UT}, d_{2D}) \\ PL_{NLOS} & \text{with probability } 1 - P_{LOS} \end{cases}$$Formula for $PL_{LOS}$ (based on TR 38.901/36.811):$$PL_{LOS} = 28.0 + 22\log_{10}(d_{3D}) + 20\log_{10}(f_c)$$Where $f_c$ is the center frequency in GHz and $d_{3D}$ is the distance in meters.
