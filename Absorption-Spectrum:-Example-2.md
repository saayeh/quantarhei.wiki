### Absorption Spectrum of a Dimer

We study a dimer made of 2 types of 2-level molecules. Quantarhei can plot the absorption spectrum of such aggregate through standard Redfield and F&ouml;rster calculations as was explained in [[Absorption Spectrum: Example 1|Absorption Spectrum: Example 1]]. This example shows how `AbsSpect` can be called inside a loop to plot the spectrum for different values of transition energy.     

First we import necessary classes:

    import matplotlib.pylab as plt
    from quantarhei import AbsSpect, Molecule, Aggregate, energy_units, TimeAxis, CorrelationFunction

Temperature, time axis and correlation functions are set. We consider reorganization energy `reorg = 40`:

    temperature = 300.0 # in Kelvin
    time = TimeAxis(0.0,2000,1.) # (start, number of steps, time step) in fs

    cfce_params = dict(ftype="OverdampedBrownian",
                       reorg= 40,
                       cortime=60.0,
                       T=temperature,
                       matsubara=20)

    with energy_units("1/cm"):
        cfce = CorrelationFunction(time,cfce_params)


Lists of positions (&#8491;) and transition dipole moments (D) of the two molecules are defined as:  

    locations = [[-6.5, -12, 0.0],
                 [-6.5, 0., 0.0]]

    dipoles = [[-5.5, 3.2, 0.0],
               [5.5, 3.2, 0.0]]

Let's assume that the first molecule has first excited energy = 22500 cm<sup>-1</sup>. We keep this parameter fixed through this example:

        energy1 = [0., 22500]

Now we define a function `makeAgg` which takes transition energy of the second molecule, builds the monomers and returns the aggregate:

    def makeAgg(en2_value):

        energy2 = [0., en2_value]
    
        with energy_units("1/cm"):                
             monomers = [Molecule("M1", energy1),
                         Molecule("M2", energy2)]
              

        for i in range(2):
            monomers[i].set_dipole(0,1,dipoles[i])
            monomers[i].position = locations[i]
    

        with energy_units("1/cm"):
            for j in range(2):
                monomers[j].set_transition_environment((0,1),cfce)


        Agg = Aggregate("Dimer" + str(en2_value)) # naming a dimer with the energy of its 2nd molecule

        for i in range(2):
            Agg.add_Molecule(monomers[i])

        Agg.set_coupling_by_dipole_dipole(epsr = 1.0)

        Agg.build()
    
        return Agg


We can now plot the absorption spectrum for different values of energy2. Suppose a list of such values:

    en2_list = [21600, 22000, 22400, 22800, 23200]

Resonance coupling between the monomers, dipole-dipole coupling, is 162.09 cm<sup>-1</sup> which is considerably larger than the assumed reorganization energy `reorg = 40`. Redfield theory is hence capable of calculating the absorption spectra. We saw in [[Absorption Spectrum: Example 1|Absorption Spectrum: Example 1]] that `AbsSpect` has module `plot`. Instead of using this module, one may want to directly use the data from `AbsSpect` and plot the spectrum using `plt.plot`. In this case, `a_r.axis.data` and `a_r.data` are respectively the horizontal and vertical axes of `plt.plot`. A simple code is shown here for demonstration:
     
    fig = plt.figure('Absorption Spectra')

    ax = fig.add_subplot(1,1,1)
    handles, labels = ax.get_legend_handles_labels()
    clrs = ['b', 'c', 'g', 'm', 'r']   # selected colors for different spectra

    for i in range(len(en2_list)):
        Agg = makeAgg(en2_list[i])

        (RRr,hamr) = Agg.get_RelaxationTensor(time,
                                   relaxation_theory="standard_Redfield",
                                   time_dependent=False)

   
        a_r = AbsSpect(time, Agg, relaxation_tensor=RRr, effective_hamiltonian=hamr)


        with energy_units("1/cm"):
            a_r.calculate(rwa=25000)
            plt.plot(a_r.axis.data, a_r.data, color = clrs[i], linewidth = 2, label = str(en2_list[i]))
        
    ax.legend(loc = 'upper-right')
    plt.xlim(20500,24000)        
    plt.xlabel("$\omega$ $(\mathrm{cm}^{-1})$", fontsize = 16)
    plt.ylabel('$\\alpha (\omega)\ [\mathrm{a.u.}]$', fontsize = 16)

which results in 

<img src="https://github.com/saayeh/quantarhei/blob/master/AbsSpec_Example2.png" width="520">

