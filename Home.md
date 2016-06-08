#YMR
## Giulia gattinoni
* DFT is now used also in industry, arrived?
* Solvable system with analytica solutions: available on wikipedia, little number. We need a portable system.
### DFT background.Example copper corrosion.
* BTAH attaches to surfaces and can inhibit corrosion. Questions are: 
   - position of molecules
   - size system.
   - presence of stacking, VdW interaction (important to detect some configuration)
* calculation of adsorption energy with different geom and different functionals.
### NEXAFS and XPS
* prediction of spectra: DFT basede
* PAW, substituted with a  PAW with a core hole
* XCH excited core hole: atom is constrained in an excited stte
* XAS spectra are obtained by a Fermi golden rule
* Techniques are probes of molecular disposition.

Codes are VASP and QE.

# Giorgia Fugallo
## Phonons and Thermal Properties.
 * Hitchcock posters
 * computers less efficient to keep up with Moore's law.
 * Thermoelectrics, minimize phonon heat conductivity. very little conductibility
Modelling requires
- Phonon frequencies, group velocities ( 2nd order
- Anharmonic III order with respect to displacement ( L. paulatto et al. Phys. Rev. B 87, 214303) with DF(P)T
- BTE = C_v \nabla  (\part n_v \ \part T) = \part n_v / \part t
- use of the Fermi golden rules with isotopes effects.
- Umklaup scattering reduce the momentum,
- Cite M. Omini and a. sparavigna , il nuovo cimento D 19, 1537 (1997)
Graphene: first hypotesis was to ignore phonon out of the plane (z), but they are actually about 50% of the total k.
- G. Fugallo et al. Nanoletters 14(11) 6109-6114-2015

- Callaway model: developed in 1964 for germanium 2D.
    - similar to 3D low temperature. 2D system at room temperature behaves like the 3D.  Is similar to the single mode.

### electron - phonon coupling in bismuth.
- too small for any practical applications.
- you can solve it in a adiabatic fashion


Q/A
- Lorenzo: maximum is always wrong. But also at larger temperature, so 


#Jarvist
Disorder in semicondctor for photovoltaics.
- ternary and uaternary compounds, hve lot more entropy. Even 0K, even for "perfect" crystals.
- sombrero potential. Solution are known, the probability can be derived. Then we can impose the bose distribution.
- Sturm sequencies. 

# 
### Seeback effect
* VASP+PBE sp + BoltzTrap
- Ni3Sn2S2: metallic, non magnetic, no d-states below fermi level.

#Carla Verdi
frolich e-ph coupling.  Different effects are related to real part or imaginary part of self energy.

- Electron linewidtsh and lifetimes. tau= htagliato/2 Im self energy
### MAPI
Photoluminescence PL in function of T - Laura herz
- simple model Linewidth = zero + gamma Lo
- Wright, Verdi et al. Nat commuic 7, 11755 (2016)

# F.G. Eich
modern trends in quantum magnetism
*Giant magnetoresistance: in the MR there is a bias magnet that ensure the perpendicularly of spins
* racetrack memory
* topological domain walls. If you have two voundaries and you twist the two spin vectors, the relative rotation is important. It is a topological properties.
* Skyrmions: are stable magnetic structures. you can not remove them just by applying a transformation.
    - The energy depends on the SO of the system F = ... + Sum D_ij (MixMj)
    - if you put a magnetic field , you create "fields" of strange objects.
Landau-lifshitz-gilbert equation :magnetization does notchange in magnutude delta t M = Beff x M
Free energy is constante \delta F[M} = 0

How does Magnetic interact with QM?
-Coloumb interaction is charge charge
-pauli exclusion principle

### Itinerant Magnetism: eletron gas
- H = T + W
- there is a critical density at when the exchange energy is more important than the kinetic one.
- Ruderman-Kittel-Kasuya-Yosida:
 - interaction of spin mediated by eectron gas, similar to friedel oscillation. 
### Spiral wave in uniform electron gas. HF is not the GS. So the paramagnetic gas is not the GS.
The fermi sphere is actualy  peanut like frmi surfcace, at the side of sphere there is up and down.

Spin spiral wave in gamma-iron. advances in physics 47(1), 91, 1998
### pauli hamiltonian 
-introduce spin coupling. E x p spin orbital interaction. 
- Breit hamiltonian, is the electron -electron equivalent.
Work with Gross

### Magnon with DFT

#  Tristan muller gr. Gross
### magnetic domain walls from ab initio
- usually treated semiclassical with llg approx.

- model to thread them: Short distance exchange dominates, long distance dipole dipole, higher order term in 1/c expansion QED hamiltonian  Itoh 1965
 
# Franziska hegner
### failure of DFT with prussian blue

#Lorenzo 
Spectroscopy and elecronic excitation
Is DFT good enough to describe excitation.
We need to include screenening and polarizability
### 1 particle excitation
*  1 particle exxcitation is a fermion that move in space-time
* we need a propagator that describes the IPS or fotoemision
* The propagation of a particle change the system, that change the propagation that change the propagation etc: Dyson equation
G = G_H+G_H\SigmaG_H + G_H\SigmaG_H\SigmaG_H
Dyson equation G=G_H + G_h \SigmaG

G0W0
with static hamiltonian i find a delta peak
with many body G I can observe: broadening of peak + satellites peaks..
G0W) correct the band gap rpoblem of DFT, but it is not a rigid shift.
Works well for poorly correlated

2particles neutralexcitation
neutral excitation, the charge of the sstem doesnt change: electron CB, hole VB.
RPA = you neglet the exchange correlation

RPA self consistent description of electron-hole that speak each other with some interaction bare dipole dipole
Static GW-BetherSalpeter, you create a bound state (Exciton)

* If you calculate SrTiO3 with RPA, you have an underextimated band gap and the energy is wrong.
So you need to do a quasiparticle correction. But now you overextimate., so you need to move to BSE, that rearrange te transitions weights.

### exciton wave function
*H_BSE\PSI_lamba = E_Lambda\Psy_Lambda
* you can represent the excition. 


# norah hoffman Gr. A. Rubio
DFT + QED = quantised light.
Linear TDDDFT, extended to electron-phonotn system.
*Linear 
