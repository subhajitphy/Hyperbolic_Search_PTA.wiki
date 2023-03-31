## Injection Parameters: 
$\log_{10} S=-6, \log_{10} M \ [\text{in } M_\odot]=10, b=70 \zeta, e_t=1.15, q=1, \alpha_\text{GW}=4 \ \text{hr},\delta_{GW}=-45^\circ, \psi=0^\circ \text{  and } i=0. $   
\
Our model consists of :
```
efac = parameter.Constant(1.0)
# white noise
ef = white_signals.MeasurementNoise(efac=efac)
# timing model
tm = gp_signals.TimingModel()
# Hyperbolic model parameters
hyp = memory_block_hyp()

# full model is sum of components
model = ef + tm +hyp

nstep=int(1e5)
```
The script is available [here](https://github.com/subhajitphy/gwhyp_search).
## Recovery

### Case1:
#### With 20 PSRS: 
We fix $e_t, q$ and $M$.
```
inc0=0;q0=1;M0=1e10
def memory_block_hyp(
    cos_gwtheta=np.sin(DEC_GW),
    gwphi=RA_GW,
    psi=0,
    cos_inc=np.cos(inc0),
    log10_M=np.log10(M0),
    q=q0,
    b=Uniform(50,100)("hyp_b"),
    e0=1.15,
    log10_S=Uniform(-7,-5)("hyp_S"),
    tref=tref1):
    return Deterministic(hyp_pta_res(cos_gwtheta=cos_gwtheta,gwphi=gwphi,psi=psi,cos_inc=cos_inc
                                     ,log10_M=log10_M,q=q,b=b,e0=e0,log10_S=log10_S,tref=tref),name="hyp")
```
<img src="https://user-images.githubusercontent.com/107269864/228686051-45f34e60-f7b0-4268-b34f-676258abf949.png" width=70% height=70%>

### Case2:
#### With 20 PSRS:
We fix $M$ and $q$.
```
inc0=0;q0=1;M0=1e10


def memory_block_hyp(
    cos_gwtheta=np.sin(DEC_GW),
    gwphi=RA_GW,
    psi=0,
    cos_inc=np.cos(inc0),
    log10_M=np.log10(M0),
    q=q0,
    b=Uniform(50,100)("hyp_b"),
    e0=1.15,
    log10_S=Uniform(-7,-5)("hyp_S"),
    tref=tref1):
    return Deterministic(hyp_pta_res(cos_gwtheta=cos_gwtheta,gwphi=gwphi,psi=psi,cos_inc=cos_inc
                                     ,log10_M=log10_M,q=q,b=b,e0=e0,log10_S=log10_S,tref=tref),name="hyp")

```
<img src="https://user-images.githubusercontent.com/107269864/228687313-06f09c79-1511-40e1-b8d7-f5d4aa6a980c.png" width=70% height=70%>

### Case3:
#### With 20 PSRS:
We fix mass ratio ($q$).
```
inc0=0;q0=1


def memory_block_hyp(
    cos_gwtheta=np.sin(DEC_GW),
    gwphi=RA_GW,
    psi=0,
    cos_inc=np.cos(inc0),
    log10_M=Uniform(8,10.47)("hyp_M"),
    q=q0,
    b=Uniform(50,100)("hyp_b"),
    e0=Uniform(1.1,1.3)("hyp_e"),
    log10_S=Uniform(-7,-5)("hyp_S"),
    tref=tref1):
    return Deterministic(hyp_pta_res(cos_gwtheta=cos_gwtheta,gwphi=gwphi,psi=psi,cos_inc=cos_inc
                                     ,log10_M=log10_M,q=q,b=b,e0=e0,log10_S=log10_S,tref=tref),name="hyp")
```
<img src="https://user-images.githubusercontent.com/107269864/228687533-97ec210d-a70a-4469-b6d7-6e34b0be2deb.png" width=70% height=70%>

### Case4:
#### With 32 PSRS:
We fix $M$ and $q$.
```
inc0=0;q0=1;M0=1e10


def memory_block_hyp(
    cos_gwtheta=np.sin(DEC_GW),
    gwphi=RA_GW,
    psi=0,
    cos_inc=np.cos(inc0),
    log10_M=np.log10(M0),
    q=q0,
    b=Uniform(50,100)("hyp_b"),
    e0=1.15,
    log10_S=Uniform(-7,-5)("hyp_S"),
    tref=tref1):
    return Deterministic(hyp_pta_res(cos_gwtheta=cos_gwtheta,gwphi=gwphi,psi=psi,cos_inc=cos_inc
                                     ,log10_M=log10_M,q=q,b=b,e0=e0,log10_S=log10_S,tref=tref),name="hyp")

```
<img src="https://user-images.githubusercontent.com/107269864/229108039-1bc247ef-a94d-437a-9eb7-f959fb9c4373.png" width=70% height=70%>

