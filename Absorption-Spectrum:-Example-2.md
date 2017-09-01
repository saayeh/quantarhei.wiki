### Absorption Spectrum of a Dimer

We study a dimer made of 2 types of 2-level molecules. Quantarhei can plot the absorption spectrum of such aggregate through standard Redfield and F&ouml;rster calculations as was explained in [[Absorption Spectrum: Example 1|Absorption Spectrum: Example 1]] Here we want to take different values for the energy of the second molecule and plot their absorption spectrum. An easy way to do so is to define a function to make the aggregate.    

First we import necessary classes:

    import matplotlib.pylab as plt
    from quantarhei import AbsSpect, Molecule, Aggregate, energy_units, TimeAxis, CorrelationFunction

Temperature, time axis and correlation functions are also set. We consider reorganization energy `reorg = 40`:

    temperature = 300.0 # in Kelvins
    time = TimeAxis(0.0,2000,1.) # (start, number of steps, time step) in fs

    cfce_params = dict(ftype="OverdampedBrownian",
                   reorg= 40,
                   cortime=60.0,
                   T=temperature,
                   matsubara=20)

    with energy_units("1/cm"):
        cfce = CorrelationFunction(time,cfce_params)


Lists of positions (&#8491;) and transition dipole moments (D) are considered as:  

    locations = [[-6.5, -12, 0.0],
                 [-6.5, 0., 0.0]]

    dipoles = [[-5.5, 3.2, 0.0],
               [5.5, 3.2, 0.0]]

Let's assume that the first molecule has first excited energy = 22500 cm<sup>-1</sup>:

        energy1 = [0., 22500]

Now we define a function `makeAgg` which gets transition energy of the second molecule and returns the aggregate:

    def makeAgg(en2_value):

        energy2 = [0, en2_value]
    
        with energy_units("1/cm"):                
             monomers = [Molecule("M1", energy1),
                         Molecule("M2", energy2)]
              

        for i in range(2):
            monomers[i].set_dipole(0,1,dipoles[i])
            monomers[i].position = locations[i]
    

        with energy_units("1/cm"):
            for j in range(2):
                monomers[j].set_transition_environment((0,1),cfce)


        Agg = Aggregate("Dimer" + str(en2_value))   # we want dimers have distinct names

        for i in range(2):
            Agg.add_Molecule(monomers[i])

        Agg.set_coupling_by_dipole_dipole(epsr = 1.0)

        Agg.build()
    
        return Agg

We can now plot the absorption spectrum for different values of energy2. Suppose a list of such values:

    en2_list = [21600, 22000, 22400, 22800, 23200]

Resonance coupling between the monomers, dipole-dipole coupling, is 162.09 cm<sup>-1</sup> which is considerably larger than the assumed reorganization energy `reorg = 40`. Redfield theory is hence capable of calculating the absorption spectra. We saw in [[Absorption Spectrum: Example 1|Absorption Spectrum: Example 1]] that `AbsSpect` has module `plot`. One may want to instead 
     
    for energy2val in en2_list:
        Agg = makeAgg(energy2val)

        (RRr,hamr) = Agg.get_RelaxationTensor(time,
                                   relaxation_theory="standard_Redfield",
                                   time_dependent=False)

   
        a_r = AbsSpect(time, Agg, relaxation_tensor=RRr, effective_hamiltonian=hamr)


        plt.figure('Dimer Absorption Spectrum')

        with energy_units("1/cm"):
            a_r.calculate(rwa=25000)
            a_r.plot(axis=[19000,30000,0,np.max(a_r.data)*2.1], how = '-g')


<img src="https://github.com/saayeh/quantarhei/blob/master/AbsSpec_Example2.jpg" width="520">

