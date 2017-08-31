### Absorption Spectrum of a 6-site aggregate

Here we study a 6-site aggregate made of 3 types of 2-level molecules with energies en1, en2 and en3. Quantarhei can plot the absorption spectrum of such aggregate through standard Redfield and F&ouml;rster calculations. To start, let's first import necessary classes:

    import matplotlib.pylab as plt
    from quantarhei import AbsSpect, Molecule, Aggregate, energy_units, TimeAxis, CorrelationFunction
    from quantarhei.qm import ReducedDensityMatrix

The following values of energy are assumed in cm<sup>-1</sup> and we will later use the energy unit context:

    en1 = [0.0, 22500]
    en2 = [0.0, 22000]
    en3 = [0.0, 21300]

Positions are in &#8491;:  

    locations = [[-6.5, -12, 0.0],
                 [-6.5, 0., 0.0],
                 [6.5, -5, 0.0],
                 [-20, -5, 0.0], 
                 [20, -2.4, 0.0], 
                 [10, 2.7, 0.0]]

For transition dipole moments (Debye) we have 

    dipoles = [[-5.5, 3.2, 0.0],
               [5.5, 3.2, 0.0],
               [3.5, -3.2, 0.0],
               [-3.5, -3.2, 0.0],
               [1.6 , 6.3,  0.0],
               [1.6 , 6.3,  0.0]]

We assume monomers M0 to M5 take parameters as follows: M0 and M1 have energy en1, M2 and M3 have en2, and the last two take en3:    
                 
    mnr = [] 
    with energy_units("1/cm"):
        for i in range(2): 
            mnr.append(Molecule("M" + str(i), en1))
            mnr[i].set_dipole(0,1,dipoles[i])
        for i in range(2,4): 
            mnr.append(Molecule("M" + str(i), en2))
            mnr[i].set_dipole(0,1,dipoles[i])
        for i in range(4,6): 
            mnr.append(Molecule("M" + str(i), en3))
            mnr[i].set_dipole(0,1,dipoles[i])
        
 Positions are also assigned to the monomers through       

    for i in range(6):
        mnr[i].position = lcn[i]
    
Temperature, time axis and correlation functions are also set: 

    temperature = 300.0 # in Kelvins
    time = TimeAxis(0.0,10000,1.) # (start, number of steps, time step) in fs

    cfce_params = dict(ftype="OverdampedBrownian",
                   reorg= 20,
                   cortime=60.0,
                   T=temperature,
                   matsubara=20)

    with energy_units("1/cm"):
        cfce = CorrelationFunction(time,cfce_params)

    with energy_units("1/cm"):
        for j in range(6):
            mnr[j].set_transition_environment((0,1),cfce)

Now we can build the aggregate "SixSiteAgg" and add the monomers and couplings to it:

    AG = Aggregate("SixSiteAgg")

    for i in range(6):
        AG.add_Molecule(mnr[i])

    AG.set_coupling_by_dipole_dipole(epsr = 1.0)

    AG.build()

Hamiltonian of the aggregate is then
 
    HH = AG.get_Hamiltonian()

One can now call the relaxation tensor with desired theory for the calculation of absorption spectrum. Let's use standard Redfield theory:
 
    (RRr,hamr) = AG.get_RelaxationTensor(time,
                                   relaxation_theory="standard_Redfield",
                                   time_dependent=False)

Absorption spectrum is therefore:
   
    a_r = AbsSpect(time, AG, relaxation_tensor=RRr, effective_hamiltonian=hamr)

We are now ready to plot it:

    plt.figure('abs')

    with energy_units("1/cm"):
        a_r.calculate(rwa=25000)
        a_r.plot(axis=[19000,26000,0,numpy.max(a_r.data)*2.1])

Here is the plot for three values of reorganization energy: 20 cm<sup>-1</sup> (blue), 70 cm<sup>-1</sup> (red), 140 cm<sup>-1</sup> (green).

<img src="https://github.com/saayeh/quantarhei/blob/master/abs_Example1.png" width="520">

Broadening of the spectrum as reorganization energy increases can clearly be seen. One could also set `relaxation_theory="standard_Foerster"` and get the absorption spectrum calculated by F&ouml;rster theory.