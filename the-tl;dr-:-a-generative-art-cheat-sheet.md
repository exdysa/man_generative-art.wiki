
AI TEXT TO IMAGE ART : THE TL;DR & NO EXPLANATION REFERENCE
***
```   
|samplers ranked by 
                    quality/step count/realism/usefulness (OPINION)
                    speed/convergence (OBJECTIVE vs Euler)

                CONVERGENCE     SPEED   QUALITY         STEP    DETAILS REALISM TL;DR
dpm++ 2M        (+converge)             ++q with karras >17             +real   control             
lms             (-converge)             +q with karras  >30 steps
ddim            (- until 15 steps)      ++quality       >15 -30                 speed
++ sde          (-converge)     x2      ++q w/o karras,         step flux       diversity
dpm++ 2m sde    (-converge)     x2      +q, exponential                         diversity

euler                           deterministic           20-30                   speed, reliability
unipc                                                   15-25   5-10    +real   speed
plms            (-converge)     -quality                        obsolete

euler ancestral (-converge)     non deterministic       30+                     diversity   
dpm fast        (-converge)     faster                  <60                     speed
heun            (+converge)     x2      +quality        15-20           +real   accuracy

dpm2            (+converge)     x2      +quality                                control
dpm++ 2sa       (-converge)     x2      +quality                                diversity
dpm2 ancestral  (-converge)     x2      add karras?     >30                     diversity
dpm++ 3m sde    (-converge)     x2      +q(karras/expo) 30-60   cfg flux        diversity
dpm adaptive    (++converge)    x4      -quality        N/A,    ultra slow  
ddpm                                                    high    obsolete        quality
```