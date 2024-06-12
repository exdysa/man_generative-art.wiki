
AI TEXT TO IMAGE ART : THE TL;DR & NO EXPLANATION REFERENCE

> spurious claims made as of 6/11/24. Correct me in DMs or put me on blast in ComfyUI channel on Matrix.

***

```    THINGS WITH BIG EFFECT

                    A SIMPLE DESCRIPTION    MORE TECHNICAL DESCRIPTION      
    checkpoint      image data              a trained diffusion model
    lora            prioritize attributes   attention weight modification 
    hypernetwork    add attributes          attention network addition
    embedding       add new keywords        textual inversion
    prompt          idea for the image      content to be denoised from the latent
    cfg             contrast/blur           prompt guidance (1 - looser / stricter + 16...n)
    dimensions      composition/proportions pixel count/arrangement
    latent          smol space              scaling space where noise gets manipulated
    seed            most aspects changes    randomness/reproducibility
    sampler         most aspects changes    method of interpreting image from noise
    scheduler       balance accuracy/speed  speed and scale of noise prediction
    vae             smol space in/out       latent space encoding/decoding
    Upscale         enlarger models         the biggest details

    THINGS WITH SMALLER EFFECT

                    DESCRIPTION             OPINION
    clipskip        aesthetic/base function effect depends on preference & checkpoint training
    text g (xl)     natural language prompt VIT-G, the sd 2.1 interpreter, more fluid
    text l (xl)     tags, comma separated   VIT-L, the sd 1.5 interpreter, limited
    l+g combined    changes aesthetics      often better vs l+ and g+ different, but not always
    freeu(v2)       general aesthetics      good. mostly chaos or contrast adjustment
                                            b increase / s  decrease) b=stronger
    koya            accuracy improvement    essential for generating dimension exceeding specs
                                            pixel areas : sd = 512x512, xl = 1024x1024, etc
                                            other times? :shrug:
    taesd/taesdxl   speed & proofing        fast but lossy, good for 'sketching')
    fp16            sometimes helps speed   essential for low ram users
    lcm lora        speed                   fast, strict (ddim+sgm uniform, tcd scheduler ++quality)
    PCM LORAS       speed                   faster, strict ddim/euler simple/sgm/ddm_uniform



|samplers ranked by 
                    quality/step count/realism/usefulness (OPINION)
                    speed/convergence (OBJECTIVE vs Euler)

                CONVERGENCE     SPEED   QUALITY         STEP    DETAILS REALISM TL;DR
dpm++ 2M        (+converge)             ++q with karras >17             +real   control             
lms             (-converge)             +q with karras  >30 steps
ddim            (- until 15 steps)      ++quality       >15 -30         -real   speed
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

***

> Sources that I may or may not have read yet:
> * [https://arxiv.org/abs/2106.04560 ViT Models](https://arxiv.org/abs/2106.04560)
> * [https://arxiv.org/abs/2305.08891 ZSNR](https://arxiv.org/abs/2305.08891)
> * [https://arxiv.org/abs/2311.05556 LCM-LoRA](https://arxiv.org/abs/2311.05556)
> * [https://arxiv.org/abs/2311.17137 Intrinsic LoRA](https://arxiv.org/abs/2311.17137)
> * [https://arxiv.org/html/2312.00858v2 DeepCache](https://arxiv.org/abs/2312.00858v2)

> * [https://arxiv.org/abs/2107.10833 RealESRGAN](https://arxiv.org/abs/2107.10833)

> * https://stable-diffusion-art.com/samplers/
> * https://blog.segmind.com/segmind-vega-2/

> * [https://arxiv.org/abs/1910.04867 VTAB benchmark](https://arxiv.org/abs/1910.04867)

