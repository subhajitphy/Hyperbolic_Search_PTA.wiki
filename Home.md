Welcome to the Hyperbolic_Search_PTA wiki!
## The prefit-residual Format
$$R(t)=S \ R_\text{phase}(t), \text{   with} \ S=\frac{G M x_0}{c^2 D_L} \ T_\text{span}$$ 
## Injection Parameters: 
$\log_{10} S=-6, \log_{10} M=10, b=70 \zeta, e_t=1.15, q=1, \alpha_\text{GW}=4 \ \text{hr},\delta_{GW}=-45^\circ, \psi=0^\circ \text{  and } i=0. $

## Recovery

### Case1:
```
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
<img src="https://user-images.githubusercontent.com/107269864/228686051-45f34e60-f7b0-4268-b34f-676258abf949.png" width=50% height=50%>

                  