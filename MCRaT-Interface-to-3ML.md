# Here I am documenting my attempt to follow the documentation to use ronswanson to create 3ML tables that can be used to fit MCRaT predictions to data. 

## First, lets import various libraries that we need
```
import processmcrat as pm

import numpy as np
import ronswanson as dukesilver

from pathlib import Path
from typing import Dict
```

## Then, lets create the class that we need to interface with ronswanson
```
class McratSimulation(dukesilver.Simulation):
    def __init__(
        self,
        simulation_id: int,
        mcrat_sim_dir: Path,
        mcrat_frame_num: int,
        parameter_set: Dict[str, float],
        energy_grid: np.ndarray,
        out_file: str,
    ) -> None:
        
        #need to get our dataset loaded with stokes parameters
        self.mcrat_sim=pm.McratSimLoad(str(mcrat_sim_dir)) 
        self.mcrat_sim.load_frame(mcrat_frame_num, read_stokes=True)
                
        super().__init__(simulation_id, parameter_set, energy_grid, out_file)

    def _run_call(self) -> np.ndarray:
        # how parameters are translated into
        # spectral output
        
        #need to specify observer location with respect to jet axis
        theta=self._parameter_set["theta"]
        dtheta=self._parameter_set["dtheta"]
        
        #need to specify location of observer, should not change
        r_obs=self._parameter_set["r_obs"]
        
        #need to specify the hydro frames per second, should not change
        fps=self._parameter_set["fps"]
        
        #need to specify the time bin min and max values, can be one time bin or many time bins
        tmin=self._parameter_set["tmin"]
        tmax=self._parameter_set["tmax"]
        
        
        #need to set our obsevation parameters
        observation=pm.MockObservation(theta, dtheta_deg, r_obs, fps, mcratsimload_obj=self.mcrat_sim)
        
        #need to get spectral information
        spect_count_dict=observation.spectrum(tmin, tmax, spectrum_unit=unit.count/unit.s/unit.eV,\
                                      energy_range=[10**-7, 10**5]*unit.keV, delta_energy=1.26*unit.keV)
        
        #output_0 is the photon count spectrum in units of photons/s/keV
        #output_1 is the polarization degree
        #output_2 is the polarization angle in degrees
        #output_3 is the polarization degree error
        #output_4 is the polarization angle error in degrees
        self._energy_grid[0].grid=spect_count_dict['energy_bin_center']
        self.spectrum=spect_count_dict['spectrum']
        self.spectrum_err=spect_count_dict['spectrum_errors']
        self.polarization_deg=spect_count_dict['pol_deg']
        self.polarization_ang=spect_count_dict['pol_angle']
        self.polarization_deg_err=spect_count_dict['pol_deg_errors']
        self.polarization_ang_err=spect_count_dict['pol_angle_errors']


    
        return dict(output_0=self.spectrum, output_1=self.polarization_deg, output_2=self.polarization_ang, 
                   output_3=self.spectrum_err, output_4=self.polarization_deg_err, output_5=self.polarization_ang_err)
```