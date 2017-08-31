### Population dynamics of an 8-site aggregate

The followings are Quantarhei classes that we will need in this example:

    from quantarhei import Molecule, Aggregate, energy_units, eigenbasis_of, TimeAxis, CorrelationFunction
    from quantarhei.qm import ReducedDensityMatrix
    
Here we study the population dynamics, governed by Redfield and F&ouml;rster theories, in an aggregate
of 8 molecules. We assume that the molecules are two-level systems whose ground states
take the same energy 0.0. For simplicity, consider only two types of molecules
with energies (in cm<sup>-1</sup>) set as follows:

    en1 = [0.0, 22500]
    en2 = [0.0, 22000]

We place the molecules on a two-dimensional plane with coordinates (in &Aring;):

    locations = [[-6.5, -5, 0.0],
                 [-6.5, 5, 0.0],
                 [6.5, -5, 0.0],
                 [6.5, 5, 0.0],
                 [-20, -5, 0.0], 
                 [-20, 5, 0.0], 
                 [20, -5.7, 0.0], 
                 [20, 5.7, 0.0]]

We may also want to assign transition dipole moments to the molecules. The default unit for dipole moments is Debye. A list of dipole moments will look like:

    dipoles = [[-5.5, 3.2, 0.0],
               [5.5, 3.2, 0.0],
               [-5.5, -3.2, 0.0],
               [5.5, -3.2, 0.0],
               [5.5, 3.2, 0.0],
               [5.5, 3.2, 0.0],
               [1.6 , 6.3,  0.0],
               [1.6 , 6.3,  0.0]]

We can now define the monomers using Molecule class. To have a simpler and more compact look, let's make a list of monomers which we call mnr. Assume that the first 6 molecules have energy en1 and the last 2 have en2. With the same order, they take dipole moments and locations from the lists above. Hence, we make M0, M1, ... and M7 as follows:

    mnr = [] 

    with energy_units("1/cm"):
        for i in range(6): 
            mnr.append(Molecule("M" + str(i), en1))
            mnr[i].set_dipole(0,1,dipoles[i])

        for i in range(6, 8): 
            mnr.append(Molecule("M" + str(i), en2))
            mnr[i].set_dipole(0,1,dipoles[i])
          
Next, we assign the positions of molecules to mnr:

    for i in range(8):
        mnr[i].position = locations[i]
    

Other needed parameter in the calculations of dynamics is temperature with default unit Kelvin:

    temperature = 300.0 

Time axis on which the dynamics is calculated takes three numbers: (start, number of steps, time step) and the default unit is fs. We define it using TimeAxis imported from Quantarhei:

    time = TimeAxis(0.0,10000,1.)

So far we have been concentrating on the System of monomers. Now we need to introduce the parameters of the Bath (environment). This is done through introducing correlation functions which take different parameters. For instance:

    cfce_params = dict(ftype="OverdampedBrownian",
                                    reorg= 40,
                                    cortime=60.0,
                                    T=temperature,
                                    matsubara=20) 

Correlation functions are then 

    with energy_units("1/cm"):
        cfce = CorrelationFunction(time,cfce_params)

and are connected to the monomers by

    with energy_units("1/cm"):
        for j in range(8):
            mnr[j].set_transition_environment((0,1),cfce)
                   
Finally, an Aggregate object called "EightSiteAgg" will be

    AG = Aggregate("EightSiteAgg")

to which we add the molecules

    for i in range(8):
        AG.add_Molecule(mnr[i])
    
Now let's assume Coulombic interaction with dipole-dipole approximation between excited states of the molecules. Also, relative permittivity of the bath can be set as a parameter `epsr`:

    AG.set_coupling_by_dipole_dipole(epsr = 2.0)

Aggregate object is now ready to be built. This has to be done before it is used

    AG.build()

Now we ask the Aggregate to give us the Hamiltonian

    H = AG.get_Hamiltonian()

and we can also print it in desired energy units:

    with energy_units("1/cm"):
        print(H.data)

To start simulating the dynamics, let's first define and set the initial reduced density matrix. Quantarhei does it through a class we already imported, and it takes the dimension of the Hamiltonian as its input parameter (here `H.dim=9`):

    rho_i = ReducedDensityMatrix(dim=H.dim) 
    
    rho_i.data[1,1] = 0.3
    rho_i.data[3,3] = 0.7
            
In this way, we specifically set the initial density matrix in the site basis. For instance, here sites 0 and 2 are initially populated. Note that the the population of the first site is in `rho_i.data[1,1]` and not `rho_i.data[0,0]`. Instead of the site basis, we could initialize the system in the excitonic basis using the context `eigenbasis_of(H)`:

    with eigenbasis_of(H):
        rho_i.data[1,1] = 0.3
        rho_i.data[3,3] = 0.7
            
rho_i then needs to be normalized for which we use:

    rho_i.normalize2()
    
Once the initial density matrix is prepared, we call the propagator with desired relaxation theory. For instance, let's use standard Refield theory:
 
    prop_r = AG.get_ReducedDensityMatrixPropagator(time,
                                             relaxation_theory="standard_Redfield", 
                                             secular_relaxation = True)
                                             
    pr_r = prop_r.propagate(rho_i, method="short-exp")

We may now want to save the data of this density matrix:

    pr_r.save_data("FilePath")

or plot it:

    pr_r.plot()
    
This command also accepts arguments like `coherences = False` in case we are only interested in the populations. For reorg=40 cm<sup>-1</sup>, and in the site basis, we get:

<img src="https://github.com/saayeh/quantarhei/blob/master/R_site_Example1.png" width="520">

Here we only showed the first 1000 fs. We can also plot the populations in the excitonic basis for which we use:

    with eigenbasis_of(H):
        pr_r.plot()
 
and the result is 

<img src="https://github.com/saayeh/quantarhei/blob/master/R_excitonic_Example1.png" width="520">

for the first 4000 fs. A simple code could clearly show that these excitonic states approach thermal equilibrium. We extend `time` to 60,000 fs to give enough time for thermaliztion. To draw the thermal states, one also needs to import `kB_intK` as

    from quantarhei.core.units import kB_intK

and then we can simply add thermal states to the excitonic plot:

    with eigenbasis_of(H):
        pop = numpy.zeros((time.length,9),dtype=numpy.float64)
        tpop = 0.0
        for i in range(1,H.dim):
            pop[:,i] = numpy.exp(-H.data[i,i]/(temperature*kB_intK))
            tpop += pop[1,i]

    pop[:,:] = numpy.real((pop[:,:]/tpop))
    for i in range(8):
        plt.plot(time.data, pop[:,i+1], '--k')

The resulting plot is then 

<img src="https://github.com/saayeh/quantarhei/blob/master/R_excitonic_thermal_Example1.png" width="520">

In case of strong system-bath interaction, F&ouml;rster theory is a better effective theory to describe the dynamics. For instance, consider 

    cfce_params = dict(ftype="OverdampedBrownian",
                                    reorg= 300,
                                    cortime=60.0,
                                    T=temperature,
                                    matsubara=20) 

We follow the steps that were explained before and set the relaxation theory as in

    prop_f = AG.get_ReducedDensityMatrixPropagator(time,
                                             relaxation_theory="standard_Foerster", 
                                             secular_relaxation = True)
                                             
    pr_f = prop_r.propagate(rho_i, method="short-exp")

which results in populations in the site basis:

<img src="https://github.com/saayeh/quantarhei/blob/master/F_site_Example1.png" width="520">

and in the excitonic basis:

<img src="https://github.com/saayeh/quantarhei/blob/master/F_excitonic_Example1.png" width="520">

