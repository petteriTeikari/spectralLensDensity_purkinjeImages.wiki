# Purkinje Images Primer

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/19bd0f28-33ce-45ae-9a81-5da3ad8cc630)

_Crystalline lens density from the attenuation of 4th image from the 3rd image, ([Cavero et al. 2017: Reminiscing about Jan Evangelista Purkinje: a pioneer of modern experimental physiology](https://doi.org/10.1152/advan.00068.2017))_

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/2cf83ad6-3ce7-4202-9fd0-8d769ff5b848)

_As 4th image is flipped, it is easier to distinguish automatically 3rd and 4th image if the illumination source has some mask (["gobo"](https://en.wikipedia.org/wiki/Gobo_(lighting)) put in between the fiber end and the collimator and some "relay optics"?) like the semicircular one used by Pablo Artal et al. (The Purkinje image shaping model from [Lee et al. 2006 Fake Iris Detection by Using Purkinje Image](https://doi.org/10.1007/11608288_53)_

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/68dffbb9-f914-457f-a378-aa9253d8a86a)

_3D Purkinje Images from OCT, from [Sun et al. 2014](https://doi.org/10.1117/1.OE.53.6.061704)_

# Yellowed ocular media in practice

And if you would take out the crystalline lens from aged human eye (done during cataract surgery), the result would look something like this:

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/lensYellowing.png)

***(A)** Photograph of theLens Opacity Classification System (LOCS) III score chart used for assessing cataract severity [Chylack et al. 1993](http://doi.org/10.1001/archopht.1993.01090060119035), cited in [van den Berg 2018](https://doi.org/10.1111/opo.12426), **(B)**  Human crystalline lenses at different ages ([Cogan 1981](https://doi.org/10.1001/archopht.1981.03930010349032)), **(C)** Illustration how cataract not simply changes spectral transmittance, but also causes intraocular light scatter (from [Coastal Eye Care - Maine](https://www.facebook.com/CoastalEyeMaine/posts/june-is-cataract-awareness-month-a-cataract-is-the-cloudingyellowing-of-the-natu/1535847786551554/))*

If you are interested in using these to simulate how photoreception response (whatever your interest may be, e.g. circadian rhythms, pupillary light reflex, melatonin suppression, electroretinography, EEG, you name it), you can play with these artificial light sources tabulated in csv files defined on 1 nm steps between 380 and 780 nm): https://github.com/petteriTeikari/lightLab/tree/master/database/LightSources/artificial. 

You can see the the "effective correlated color temperature (CCT)" changes quite drastically for older lenses, and one could question of using very high CCT light sources in elderly care homes for example if nothing really goes through the ocular media? Assuming that the elderly still have their natural crystalline lenses, and have not gone through a cataract surgery with a new intraocular lens (IOL)? 

And with the increasing popularity of violet-pumped white LEDs (e.g. [SORAA Bluefree/Zeroblue/Healthy](https://www.soraa.com/soraa-pro/technology/zeroblue.php), [Nichia Optisolis](https://www.nichia.co.jp/en/product/led_sp_optisolis.html), [YUJILEDS VTC range](https://www.yujiintl.com/tunable-spectrum.html), [Seoul SunLike](http://www.seoulsemicon.com/en/technology); and the the trend [to reduce 460 nm pumped white LEDs? (Leslie Lyons)](https://www.ledsmagazine.com/leds-ssl-design/article/14039534/is-it-time-to-say-goodbye-to-bluepump-leds-magazine)), and interesting question would be how colors are perceived and what are the nonvisual effects of such light sources through dense ocular media in elderly?

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/violetPumpedLEDs_and_ocularMedia.png)

***(A)** [Petteri Teikari (2012) PhD thesis](https://tel.archives-ouvertes.fr/file/index/docid/999326/filename/TH2012_Teikari_Petteri_ii.pdf) discussion, **(B)** [SORAA Bluefree/Zeroblue/Healthy](https://www.soraa.com/soraa-pro/technology/zeroblue.php) marketing material with the violet-pumped white LED, **(C)** Nichia's alternative ([Nichia Optisolis](https://www.nichia.co.jp/en/product/led_sp_optisolis.html)) to SORAA Zeroblue line. Along with the advertised "circadian protection", the violet-pumped LEDs give broader light spectrum, thus better color rendering as well*

# Fluorescence

You can use fluorescence to measure the blue light transmittance of the crystalline lens (_see below A_ by [Broendsted et al. 2011](http://dx.doi.org/10.1159%2F000323576)), or the crystalline lens fluorescence can just interfere with clinical retinal imaging as illustrated _below B_ ([Yung et al. 2016](https://doi.org/10.1186/s40942-016-0035-x))

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/fluorescence.png)

***(A)** A schematic of the mechanism behind the Fluorotron Master for autofluorescence-based crystalline lens transmission measurement for circadian / non-image forming (NIF) photoreception studies ([Broendsted et al. 2011](http://dx.doi.org/10.1159%2F000323576)), **(B)** Excitation and emission spectra of common retinal imaging modalities. Fluorescein angiography and fundus autofluorescence operate in the blue–green spectra of visible light, while indocyanine green angiography (ICG) utilizes the infrared spectra. The crystalline lens, a common source of interference, has an emission peak similar to that of lipofuscin ([Yung et al. 2016](https://doi.org/10.1186/s40942-016-0035-x))*

# PSF of ocular media layers

It would be interesting to have some estimate of the **point-spread-function (PSF)** of the different surfaces, as remember that (from [Navarro et al. 1986](https://doi.org/10.1364/JOSAA.3.000228)):

*The **first and the fourth Purkinje images** can be considered **specular** images, whereas the **second and the third are diffuse**. The first image is specular because, in spite of the roughness of the corneal epithelium, the reflection takes place in the surface of the tear layer that covers the anterior surface of the cornea.* 

And from [Pau Santos (2018)](https://upcommons.upc.edu/handle/2117/121192):

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/pauSantos2018_fresnelEquations_purkinjeImages.png)

Thus, qualitatively it is very hard to capture the 2nd and 3rd Purkinje Images, and when you remember where the reflections are coming (see below), realistically you can hope to capture the difference between the 1st and 4th Purkinje image (i.e. the ocular media density without knowing how much cornea and crystalline lens contribute). In practice this is all you want to know when wanting to know how to pre-filter your light stimulus to ensure that the retinal irradiance / photon flux is constant across your subjects (i.e. you want to study if there are [compensatory mechanisms with aging at "ocular"/retinal/(sub)cortical level](https://doi.org/10.1371/journal.pone.0085837) with age for non-image forming (NIF) photoreception)

If you want to start measuring the wavelength-dependency of the intraocular scatter, you should do some rough modeling also on the chromatic [focal shift](https://www.edmundoptics.com/knowledge-center/application-notes/imaging/how-aberrations-affect-machine-vision-lenses/) caused by the eye and the optics of your camera. In other words, do you need to have a [superachromatic lens](https://en.wikipedia.org/wiki/Chromatic_aberration) or what is the practical significance of lens choice for the intraocular scatter measurement uncertainty?

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/purkinjeSchematics.png)

***(A)** Purkinje schematic modified from [Cavero et al. 2017](http://doi.org/10.1152/advan.00068.2017) showing the "impedance discontinuities" (if you are an electrical engineer) / refractive index discontinuities (optics) which cause the reflections that we call Purkinje(-Samson) images after Jan Evangelista Purkinje, **(B)** Locations of the Purkinje images assuming the Le Grand theoretical eye model and a distance of 500 mm between the object and the eye (x is taken from the corneal apex). The author also included some simulated optical layout on Zemax if you have a license and the skills for it ([Pau Santos (2018)](https://upcommons.upc.edu/handle/2117/121192)), **(C)** Purkinje images (left) from healthy eye (top) with a cataract (middle) and eye with a corneal opacification (bottom), and the corresponding 3rd Purkinje Image (P3) and 4th Purkinje image (P4) intensity profiles (right). The values of P3 and P4 contrasts are also given ([Pau Santos (2018)](https://upcommons.upc.edu/handle/2117/121192)).*

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/ocularMediaParameters.png)

***(A)** Scale model of the eye ([http://hyperphysics.phy-astr.gsu.edu/](http://hyperphysics.phy-astr.gsu.edu/hbase/vision/eyescal2.html)), **(B)** Main characteristics of Liou-Brennan model eye for each of the ocular surfaces [Pablo Benito Lopez, 2015](https://www.research.manchester.ac.uk/portal/en/theses/measuring-and-modelling-forward-light-scattering-in-the-human-eye(6bcbd5df-0e0b-428d-b250-30db2bb547fc).html).*

## Zemax model with proper optomechanical alignment?

Might take some optimization to get nicely separated Purkinje Images (see below A for [Pau Santos (2018)](https://upcommons.upc.edu/handle/2117/121192)'s analysis on the relation image size and object distance) with extra set of non-Purkinje reflection possibly occurring (see below B from [Mariana Quelhas Dias Rodrigues Almeida (2012)](https://www.semanticscholar.org/paper/Detection-of-purkinje-images-for-automatic-of-and-Almeida/9e9cf0d52edded3151898e21db6634d98a8b6f9b)). 

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/purkinjeImageSeparation.png)

***(A)** [Pau Santos (2018)](https://upcommons.upc.edu/handle/2117/121192), **(B)** from [Mariana Quelhas Dias Rodrigues Almeida (2012)](https://www.semanticscholar.org/paper/Detection-of-purkinje-images-for-automatic-of-and-Almeida/9e9cf0d52edded3151898e21db6634d98a8b6f9b)*

You can see nicely from the little animation from [Tabarnero and Artal 2014](https://doi.org/10.1371/journal.pone.0095764), how Purkinje Images move in relation to eye movements (Explaining why Purkinje images have been used for eye tracking purposes, see e.g. [Cornsweet and Crane 1973](https://doi.org/10.1364/JOSA.63.000921); and to aid the detection of fake eyes in biometric applications, see e.g. [Lee et al. 2008](https://doi.org/10.1117/1.2947582))

![alt text](https://s3-eu-west-1.amazonaws.com/ppreviews-plos-725668748/1553946/preview.gif)

*9° center to temporal (abducting) saccade. The tracking of the **1st Purkinje image** (corneal reflection) was marked with a **white** filled circle while tracking of the **4th Purkinje image** (lens posterior surface reflection) was marked in **green**. The pupil profile was characterized with a solid red line and its center marked in a **red dot**. Crystalline lens reflection (4th Purkinje image) wobbled for a fraction of a second after the saccadic movement. Some wobbling of the pupil center was also visible but to a less extent than the crystalline lens wobbling.*

[Aguirre 2019](http://dx.doi.org/10.1038/s41598-019-45827-3) has also open-source 3D ray-tracing MATLAB code for modeling the entrance pupil of the human eye, available in [https://github.com/gkaguirrelab/gkaModelEye](https://github.com/gkaguirrelab/gkaModelEye), that could be used potentially.

# Camera Modeling

At the moment the camera's quantum efficiency is imported with no idea of the absolute irradiance / photon flux of the light source(s) used. You want your setup to comply to the standard [ISO 15004-2:2007 “Ophthalmic instruments -- Fundamental requirements and test methods - Part 2: Light hazard protection”](https://www.iso.org/standard/38952.html) to not cause hazard for the eyes of the subjects. This in turn means that you should calculate your absolute irradiances in any case, and then you could plug those values to your camera model and measure/estimate the effect of camera selection to your final ocular media density estimates?

[Pau Santos (2018)](https://upcommons.upc.edu/handle/2117/121192) serves again as nice reference how to calculate the limit values for continuous-wave instruments (opposed to pulsed light source with high peak values):

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/safetyLimits.png)

_Table 3.2 of the ISO 15004-2:2007 “Limit values for continuous wave instruments”, Group 1 limit values for continuous wave instruments (Table 2, 5.4.1.4 of the ISO 15004-2:2007; Table 2, 5.4.1.6 of the ISO 15004-2:2007)_

## Illumination compensation

You can use the spectral sensitivity (defined either for photon flux or for irradiance) to increase the intensity of wavelengths for which your camera's sensor is less sensitive. For example, our example the sensor Sony IMX252 of FLIR-Blackfly-S-USB3 is the least sensitive to 380 nm (within the range 380-700nm, _see below_)

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/cameraSensitivity_IMX252_Sony_FLIR_Blackfly.png)

The correction is not that massive in the end (2.5x increase ~ 0.4 log unit increase) compared for example to the 10x (1 log unit) increase of 410 nm light stimulus by [Johnson et al. 1993](https://www.ncbi.nlm.nih.gov/pubmed/8302531) who had otherwise problems in detecting 4th Purkinje image at all.

Raspberry Pi camera spectral sensitivities would be like these:

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/3b9a15ba-83fd-43cb-ad32-9b017c98b36b)

_(left) https://github.com/bluegreen-labs/raspberry_pi_camera_responses, (right) https://github.com/bluegreen-labs/raspberry_pi_camera_responses/blob/master/est-nir-response/Sony_IMX219_NIRESTIMATE_spectral_response.csv_


We can simulate (computed in [`estimate_illumination_compensation()`](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/blob/40f097a7c9f73dc0b5fa61deaaf5621fa98e5b1a/sensitivity_analysis_wrapper.m#L247)the needed illumination compensation using the ocular media model by [van de Kraats and van Norren 2007](https://doi.org/10.1364/JOSAA.24.001842) which will give a estimate for nice pre-correction in order to have a better use of the dynamic range of the camera:

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/illuminationCorrection_on_lensDensity.png)

_Note that the compensation is slightly larger per used peak wavelength when half-bandwidth (`hbw`) is really narrow, and we can see that the 410 nm light indeed attenuates around 1 log unit for the 25 year old standard observer. To reproduce this, you can run [plot_compensated_lights.m)](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/plot_compensated_lights.m) which will load the pre-computed variables from `compensated_lights.mat`_

We can then combine the camera sensitivity -based compensation and lens density -based corrections (both defined for irradiance, and not for photon flux, change the flag `output_in_photons` to `true` both for `lightSource_wrapper.m` and for `define_camera_spectral_sensitivity.m`) with a standard interference filter `hbw` of 10 nm giving the following compensation curves:

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/illuminationCorrection_on_lensDensity_and_CameraSensitivity.png)

_The 60 year old template lens should have as large as 2 log unit compensation if you would be using 400 nm peak wavelengths by simple transmittance attenuation analysis_

You naturally have to take un-compensate this then in your analysis code, and use multiple exposures (HDR) to acquire both 1st and 4th Purkinje image in the elderly without intensity saturation as their intensity difference is so large.

# Problem with the pupil constriction

Increasing the corneal irradiance will cause for the pupil to constrict (PLR), possibly removing the Purkinje images behind the iris (i.e. 3rd and 4th Purkinje images). If you can do the full spectral sequence under **~240 milliseconds**, you should be able to avoid this though (_see below_). In practice you would like to have some ["modeling light"](https://www.dpreview.com/forums/thread/3921207) (e.g. NIR, or some dim long-wavelength light) to monitor the proper alignment of the eye and existence of all the Purkinje images without doing the actual measuring sequence that will cause the pupil constriction.

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/pupil_constriction_latency_PLR.png)

***(A)** A and B: the latencies of the pupillary responses for binocular and monocular presentation, respectively. • and —, data from the normal pupil; ○ and - - -, data collected for the response of the sympathectomized pupil to the same stimuli. Error bars represent SDs from the mean [Clarke et al. 2003](https://doi.org/10.1152/jn.01131.2002), **(B)** Determination of the onset of pupil contraction by using velocity and acceleration analysis. A single contraction phase of a pupil light reflex is shown, and superimposed are the velocity and acceleration (unfiltered traces are dashed). Only the velocity data have been additionally filtered (solid line). The portion of the velocity trace where maximum slope occurred is the time when the acceleration trace showed a well-defined trough, and this was the time when the onset of pupil contraction was defined (vertical line). [Bergamin and Kardon 2003](https://doi.org/10.1167/iovs.02-0468), **(C)** Series of linear correlations comparing the latency of the right and left pupils recorded simultaneously in one typical normal subject at multiple light intensities applied to the right and left eyes (eight repetitions per intensity and eye). In each panel, the linear correlation is shown for all 80 reflexes (open circles and dashed line) and also for the mean latency derived from each set of eight light reflexes at the five stimulus intensities applied to each eye (10 filled circles and solid line). Circles at data points with the same latency are superimposed. Four different data samples for the right versus left pupil latencies are shown: the video recording of data at 60-Hz (A), the 1000-Hz data derived from the photodiode (B), the interpolated data at 60 to 300 Hz (C), and the reduced 1000- to 58.8-Hz data (D). The correlation of latency between the right and left pupils was better when the eight reflexes for each stimulus intensity were averaged. [Bergamin and Kardon 2003](https://doi.org/10.1167/iovs.02-0468).*

# Limitations

 Lack of spatial map

We really cannot get the crystalline lens density as a spatial map (as possible with SS-OCT with NIR Laser, see e.g.  [Alberto de Castro et al. 2018](https://doi.org/10.1167/iovs.17-23596); and EU's [Galahad Project](https://galahad-project.eu/) for developing low-cost supercontinuum light sources allowing visible light OCT, e.g. [Shu et al. 2019](https://dx.doi.org/10.21037%2Fqims.2019.05.01) and [Chong et al. 2018](https://doi.org/10.1364/BOE.9.001477)), thus the interest of big pharma is probably limited for using Purkinje images-based system to track the efficacy of their cataract-stopping/reversing medication. Likewise, some researchers working on Alzheimer's Disease might want to revisit the "biomarker hunt" with equatorial supranuclear cataracts below the lens capsule (see e.g. [Goldstein et al. 2003](https://doi.org/10.1016/S0140-6736(03)12981-9), [Michael et al. 2013](https://doi.org/10.1016/j.exer.2012.10.012); and reviewed by [Chang et al. 2014](https://doi.org/10.1016/j.jalz.2013.06.004). See below examples of SS-OCT scans:

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/OCT_crystallineLens.png)

***(A)** Optical coherence tomography images obtained from the CASIA2 anterior and posterior lens boundary are automatically drawn (orange dot lines), and their curvatures are calculated by the built-in software. Optic axis of lens (vertical orange dot lines) and vertex normal (vertical blue solid line) are automatically drawn and crystalline lens thickness is also calculated by the built-in software (vertical orange solid line) [Shoji et al. 2016](http://dx.doi.org/10.1136/bmjophth-2016-000058), **(B)**  Post-processing of volumetric SS-OCT data of the 26-yo healthy young subject. (a) Signal from the lens of the motion-corrected volumetric data is segmented. Anterior and posterior capsule, anterior and posterior cortex and the nucleus are segmented to enable determination of different parameters in those components. (b) Sagittal (side) projection (MIP) of the crystalline lens. (c) Examples of en-face projections of the lens capsule, nucleus and the cortex. Images were not corrected for light refraction [Grulkowski et al. 2018](https://doi.org/10.1364/BOE.9.003821), **(C)** . Posterior subcapsular cataract imaged with the SS-OCT in a 53-year-old (top row) and a 77-year-old (bottom row) pre-cataract surgery male patient. Central cross-section (A, E), lateral projection (B, F) of the maximum intensity, axial projection of the anterior (C, G), and the posterior (D, H) part of the crystalline lens. Although the anterior segment of the crystalline lens (C, G) seems normal, the observation of the posterior segment (D, H) reveals the shape and extent of the posterior subcapsular cataract. Scale bars: 1 mm [Alberto de Castro et al. 2018](https://doi.org/10.1167/iovs.17-23596).*

 Need for high dynamic range -> higher setup cost

The "need for >8-bit dynamic range increased the cost of the camera needed, thus some computational approaches are needed for "multiframe-HDR" probably and use of some embedded deep learning-"compatible" platform such as NVIDIA Nano / NVIDIA Xavier NX (see [define_camera_spectral_sensitivity.m](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/blob/37c7bdd0cd91462e6c85d4375b8289488a8eb66a/define_camera_spectral_sensitivity.m#L57) for some links to start your search)

Computational imaging quite of an "umbrella term", and if the term is a bit new to you, you could check this nice layman overview: [vision-systems.com Improve your vision system with computational imaging](https://www.vision-systems.com/lighting-optics/article/14073172/improve-your-vision-system-with-computational-imaging), _see below_

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/CI.png)

# Multiframe acquisition with multiple exposure -> cheaper

Might just be a lot easier to go with a cheap camera (even as cheap as the [Raspberry Pi Camera Module V2](https://www.lifewire.com/which-raspberry-pi-camera-module-should-you-buy-4090303) based on [Sony IMX219](https://github.com/techyian/MMALSharp/wiki/Sony-IMX219-Camera-Module), see e.g. [Pagnutti et al. (2017)](https://doi.org/10.1117/1.JEI.26.1.013014); [Wilkes et al. (2016)](https://doi.org/10.3390/s16101649); [Bowman et al. 2019](https://arxiv.org/abs/1911.13295); and [Chen and Mukai 2017](https://dx.doi.org/10.1155%2F2017%2F4526243) for a fundus imaging example with Raspberry Pi). Raspberry Pi V2 seems a like nice low-cost choice as people have already used it in scientific projects, with measured technical parameters, compared to non-brand generic "Aliexpress" board cameras (or [Google Coral Camera](https://www.arrow.com/en/research-and-events/articles/google-coral-camera-vs-raspberry-pi-camera-v2))?

And acquire each wavelength at multiple exposures with this "low-cost" camera (still 10-bit RAW though with SOny IMX219)? 

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/raspberryPi_calibration.png)

***(A)** [Pagnutti et al. (2017)](https://doi.org/10.1117/1.JEI.26.1.013014): "Laying the foundation to use Raspberry Pi 3 V2 camera module imagery for scientific and engineering purposes", **(B)** [Wilkes et al. (2016)](https://doi.org/10.3390/s16101649): "Ultraviolet Imaging with Low Cost Smartphone Sensors: Development and Application of a Raspberry Pi-Based UV Camera", **(C)** [Bowman et al. 2019](https://arxiv.org/abs/1911.13295): "Flat-field and colour correction for the Raspberry Pi camera module".*

Each wavelength of course will then a lot longer, e.g. if you are now doing 15 ms per frame (e.g. at 60 fps) and using the typical "0 EV / -2EV / 2 EV" scheme, one wavelength would take 78.75 ms to acquire (15 ms / 3.75 ms / 60 ms). And you could "safely acquire" 2 wavelengths before the pupil constriction kicks in. Whereas with single exposure, you could have done 12 wavelengths easily (assuming that you can switch your light sources that fast, true for LEDs, not true for Xenon source with filter wheel necessarily). And with the multiple frames, you have to add some code to handle the motion artifacts and ghosting between the frames.

From an implementation point of view, things of course get easier if you have cameras with some sort of "embedded HDR mode", e.g. like in [Ximea](https://www.ximea.com/en/industrial-camera-guide)'s ["HDR mode - FT-0630 High Dynamic Range (HDR)"](https://www.ximea.com/support/wiki/allprod/HDR_mode) (_see below_)

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/ximea_HDR.png)

***(A)** Linear exposure mode, **(B)** As you can see with "Piecewise Linear Response (PWLR)", now the features are visible in "overexposed" areas in HDR mode, and CamTool enables to set HDR parameters.*

For desktop setup calibration purposes, you can use some high-end industrial cameras such as [pco.edge 4.2](https://www.pco.de/scientific-cameras/pcoedge-42/) that as a 16-bit dynamic range with [github.com/AndrewGYork](https://github.com/AndrewGYork/tools/blob/master/pco.py), the dynamic range matching high-end consumer DSLRs (_below A_). The increased precision at the analog/digital (A/D) converter does not necessarily lead to increased "effective dynamic range", and you might just encode noise with more bits (_below B_). Likewise, lower sensor temperature lead to higher dynamic ranges (_below C_). For example [pco.edge 4.2
](https://www.pco.de/scientific-cameras/pcoedge-42/) can be stabilized at 0°C / +5 °C / +7 °C, [pco.edge 4.2 bi](https://www.pco.de/scientific-cameras/pcoedge-42-bi/) can be cooled down to -25 °C air & water cooling, and [Gpixel GSENSE400](https://www.ximea.com/en/products/xilab-application-specific-custom-oem/scientific-scmos-with-cooling/gpixel-gsense400-cooled-scientific-cmos-camera?responsivizer_template=desktop) down to -25 °C with Peltier cooling (95 dB dynamic range, [~16 bits](https://hamamatsu.magnet.fsu.edu/articles/dynamicrange.html)). Whole another thing, if you want to invest in such a camera just for the "desktop reference" :)

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/HDR_basics.png)

***(A)** Illustration of dynamic ranges in commercial DSLR cameras. Dynamic range per pixel of sensors. NOTE: this is the capability of the sensor, NOT what the camera can actually deliver in a single exposure. Many sensors are limited to just under 12 photographic stops by the camera's 12-bit analog-to-digital (A/D) converter. The 14-bit A/D limit is difficult to achieve in the high speed, low power applications of a digital camera, thus current 14-bit cameras are only slightly improving over 12-bit systems. Look for future DSLRs to use 16 bit A/Ds. The film dynamic range is for similar spatial resolution as the digital sensors and applies to slide film; print film does slightly better, but is not up to the large pixel digital cameras [Digital Camera Reviews and Sensor Performance Summary by Roger N. Clark](https://clarkvision.com/imagedetail/digital.sensor.performance.summary/)*, 

***(B)** This diagram shows how the linear response of a digital sensor maps to the number of EV you can potentially capture. Note how the brightest stop of light takes up 1/2 of the available values of your Raw file. A 14-bit Raw file won't generally give extra highlight capture, it'll mean having sufficient Raw numbers left to be able to capture detail in the shadows. And if your camera is swamped by noise before you get to 14EV (most are), all this extra data will effectively be used to record shadow noise [Raw bit depth is about dynamic range, not the number of colors you get to capture](https://www.dpreview.com/articles/4653441881/bit-depth-is-about-dynamic-range-not-the-number-of-colors-you-get-to-capture)*,

***(C)** The dynamic range of a particular CCD is dependent upon several variables. Dark current is strongly influenced by temperature, doubling every 8 to 10 degrees Centigrade. At higher temperatures, dark current is dominant, while at lower temperatures, dynamic range is determined by the noise of the output amplifier. The amount of dark charge collected in each pixel is dependent not only on the device temperature, but also on the integration time and the storage time before readout. The noise level is also proportional to the bandwidth of the read-out amplifier, which is influenced by pixel transfer rate and is thus affected by the clock frequency. As the clocking frequency is increased, the number of dark current and shot noise electrons is correspondingly decreased and less bandwidth is required by the output amplifier and video-processing electronics. An increase in the total integration time produces an increase in dark current and a subsequent decrease in dynamic range, but this effect only comes into play at integration times exceeding 5 minutes [Hamamatsu: Dynamic Range](https://hamamatsu.magnet.fsu.edu/articles/dynamicrange.html)*.

# Ideal setup if cost would not be an issue

We could built the setup around the desire for 200ms "pupil-constriction-free" window, and in practice we would be limited by the camera and fiber attenuator speed (if we want to use one for the illumination compensation and as electronically controllable neutral density filter). Fast cameras with decent (>12-bit) dynamic range tend to be more expensive (for example the Ximea is probably around $20,000, and is not apparently even not the greatest as a camera). 

The cost of the camera depends on how many wavelengths you want to measure? For example at 10 nm intervals between 400 and 590 nm, you would need to do 20 acquisitions within 200 milliseconds (10 ms per capture), and even a relatively "slow" 100 fps camera such as the 16-bit [pco.edge 4.2](https://www.pco.de/scientific-cameras/pcoedge-42/) would be sufficient for that. And now you could potentially challenge (well validate) the [van de Kraats and van Norren 2007](https://doi.org/10.1364/JOSAA.24.001842) ocular media model, instead of acquiring just a couple of wavelengths and fitting the model to these measurements.

## "Dream setup"

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/dreamSetup.png)

***Dream setup** consists of **1) White light** source with rather flat spectrum at visible range, that can be either coherent source (e.g. [NKT SuperK Compact supercontinuum laser](https://www.nktphotonics.com/lasers-fibers/product/superk-compact-supercontinuum-lasers/), [SPD as .csv](https://raw.githubusercontent.com/petteriTeikari/lightLab/master/database/LightSources/artificial/SuperK_COMPACT_NKT_Photonics_SupercontinuumWhiteLaser_400-2400nm_y-uWperNm.txt), and see also the [EU Galahad](https://galahad-project.eu/) project in which a low-cost supercontinuum source is developed by NKT et al.), or incoherent light source (e.g. [Cermax XL3000 by Excelitas](https://www.excelitas.com/product-category/cermax-xenon), [SPD as .csv](https://raw.githubusercontent.com/petteriTeikari/lightLab/master/database/LightSources/artificial/Cermax_EX300_Xenon300W_200-1100nm_y-mWperNm.txt)), **2)** (Optional) **Neutral density filter** for illumination compensation (e.g. Thorlabs [Electronic Variable Optical Attenuators (VOA), Voltage Controlled & Fiber Coupled](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=10884#ad-image-0), *450 nm* to 600 nm), **3)** Acousto-optical tunable filter (AOTF) for filtering the fiber-delivered white light (e.g. [Gooch & Housego TF550-300-4-6-GH57A](https://gandh.com/product/tf550-300-4-6-gh57a-aotf/), `hbw` = 4 nm), that is driven by RF driver controlled by some "DAQ" solution (e.g. [LabJack T7-Pro](https://labjack.com/products/t7) or [Arduino Zero](https://store.arduino.cc/arduino-zero)), **4)** Some **collimating fiber optics** through a ["semi-circle" mask](https://www.researchgate.net/publication/26294842_Instrument_for_measuring_the_misalignments_of_ocular_surfaces/figures?lo=1) (or not) for easy distinction between 1st and 4th Purkinje image, **5) Fast camera** with good dynamic range. **6** Controlling computer (either desktop, or embedded like [NVIDIA Jetson family](https://www.anandtech.com/show/15070/nvidia-gives-jetson-xavier-a-trim-announces-nanosized-jetson-xavier-nx)), that hopefully runs some automatic visual tracking algorithm for the Purkinje Images for real-time quality control and density/scatter estimation.*

## "Feasible setup"

**More feasible setup**:

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/85b7f824-551a-453f-b768-c84a0fcc8cd5)

_(left) [Thorlabs Fiber-Coupled LEDs](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=5206), (right) any luck from Alibaba? e.g. 
 [405nm-980nm 10W Coaxial Pigtail fiber coupled laser diode module](https://www.alibaba.com/product-detail/405nm-980nm-10W-Coaxial-Pigtail-fiber_60802824346.html?spm=a2700.galleryofferlist.normal_offer.d_title.6665103eluyLTv)

Party disco lasers even more inexpensive:

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/1ba72a50-8118-48da-9340-b3a6adae387c)
_[Φ18mm/0.7in RGB Dot Laser DPSS Parts & TTL Driver Board For Sighting Device Disco DJ Party Projector Stage Lighting Diode Module](https://www.aliexpress.com/item/1005004629078676.html?src=google&src=google&albch=shopping&acnt=897-548-8760&slnk=&plac=&mtctp=&albbt=Google_7_shopping&gclsrc=aw.ds&albagn=888888&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en1005004629078676&ds_e_product_merchant_id=109155840&ds_e_product_country=FI&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=19367072877&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gclid=CjwKCAiAp5qsBhAPEiwAP0qeJtfvfcN27A9Cyt-su3KfLZotPJ9U6O6ofmLj-qTM9C3M_T90HXiU5BoCxSAQAvD_BwE&aff_fcid=32916f1457704839bd18045926c0a384-1703352392555-03632-UneMJZVf&aff_fsk=UneMJZVf&aff_platform=aaf&sk=UneMJZVf&aff_trace_key=32916f1457704839bd18045926c0a384-1703352392555-03632-UneMJZVf&terminal_id=3b41293ad2d047e1b3b493ee03f788df&afSmartRedirect=y)_

Easier to use LEDs that can be switched quickly with some low-cost electronics driving it (e.g. see various [Arduino projects](https://scholar.google.co.uk/scholar?hl=en&as_sdt=0%2C5&q=arduino+visual+stimulator+light+LED&btnG=) such as [Cao et al. 2015](https://doi.org/10.1167/15.1.27) with [TI TLC5940](http://www.ti.com/product/TLC5940?keyMatch=TLC5940&tisearch=Search-EN-everything&usecase=part-number) and [Zimmermann et al. 2020](https://doi.org/10.1101/2020.03.10.986000) with [TI TLC5947 LED driver](http://www.ti.com/product/TLC5947), with open-source software such as [QDSpy](http://qdspy.eulerlab.de/) available. You can use pre-determined neutral density filters per LED (if needed), and narrow the `hbw` with additional interference filters.

![alt text](https://raw.githubusercontent.com/eulerlab/open-visual-stimulator/master/pics/Zebrafish_Cinema.png)

[eulerlab](https://github.com/eulerlab) / [open-visual-stimulator](https://github.com/eulerlab/open-visual-stimulator) 

Some [options (from 2013)](https://www.dropbox.com/s/j1i7vuyf5lgo9za/arduinoDue_manuscript_v15-06-25_commentBoxes.pdf?dl=0) for LED drivers:

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/LED_Drivers.png)

## Temperature control and measurement

And remember to at least measure the temperature if not even control it as your wavelengths start to shift as a function of the operating temperature (not just environmental temperature)

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/20f8e6c8-7382-46b1-8142-b6c63626a489)

_[Understanding LED Internal Thermal Resistance](https://www.digikey.it/it/articles/understanding-led-internal-thermal-resistance), [Preventing Excessive LED Junction Temperature](https://www.digikey.com/en/articles/preventing-excessive-led-junction-temperature), [MechaTronix Calculation of the required LED Cooler Thermal Resistance](https://www.led-heatsink.com/thermal-calculation), [Laser Operation: Temperature Control and Mount Selection](https://www.photonics.com/Articles/Laser_Operation_Temperature_Control_and_Mount/a57161)_


# Intraocular light scatter as an extra use case for the same device?

Combination of this ocular media density assessment with the intraocular light measurement by [Pau Santos (2018)](https://upcommons.upc.edu/handle/2117/121192)) (to replace/augment [OCULUS C-Quant from 2005](https://www.oculus.de/en/products/visual-test-equipment/c-quant/highlights/) / [Visiometrics  HD Analyzer](https://www.visiometrics.com/hd-analyzer/) / [Oculus Pentacam Scheimpflug](https://www.aao.org/focalpointssnippetdetail.aspx?id=5b89b5e8-19d4-4e49-9edf-d791ce4497a1)) would be interesting? And if you put effort in making the device as inexpensive and even open-source, it could be used in a lot of photoreception laboratories and low-resource settings routinely if the user experience (UX) is good (as the cost of SS-OCT "gold standard" is quite substantial for non-spectral purposes).

You should note that Purkinje Images only measure the backward scatter (reflected back to the image sensor), and not the forward scatter that would need some psychophysics method (e.g. [CATRA](https://doi.org/10.1145/2010324.1964942), [CATRA: Cataract Maps with Snap-on Eyepiece for Mobile Phones
](https://youtu.be/V2BXSWuQO0M)). 

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/intraocularLightScatter.png)

***(left)** Angular dependence of light scattering at the center of the lens of a 50‐year‐old donor for four wavelengths indicated as 4 = 400 nm, 5 = 500 nm, 6 = 602 nm, 7 = 700 nm. The experimental data are explained with a two component model: (1) the Rayleigh component (set of four dashed lines, widely apart, showing a minimum at 90° because of the natural light correction). The Rayleigh component dominates from 40° upward, including backward (towards the slit lamp) scatter. (2) the non‐Rayleigh (i.e. Mie) component (set of four sloping dashed lines) dominating in forward direction as important for vision. The four dashed lines of this component are less widely apart because the wavelength dependence of this component is less strong., **(right)** Model PSF of the human eye for a normal case and a case with increased light scatter (black and grey respectively), compared to the two major optical phenomena, total aberration (red), and lens light scatter (green). The scatter is broken down in the Rayleigh component (dashed) and in the non‐Rayleigh component (continuous). The PSF models are according the CIE standard for the effects of scatter (glare) on the PSF, mainly based on psychophysics [Vos and van den Berg 1999](https://scholar.google.com/scholar?cites=13451261557697564070&as_sdt=2005&sciodt=0,5&hl=en). The green lines are from in vitro measurements on donor eye lenses. The red line is based on the aberration model of [Thibos et al. 2002](https://onlinelibrary.wiley.com/servlet/linkout?suffix=null&dbid=16&doi=10.1111%2Fopo.12426&key=10.1364%2FJOSAA.19.002329) for normal eyes. The black and light green lines are for the young normal condition, the grey and dark green lines are for a cataractous condition. The scatter (>1°) part of the PSF contains also contributions from the cornea, and other parts of the eye, making it a bit higher.*

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/straylight_basics.png)

***(A)** Primary sources of intraocular straylight in the normal eye: corneal scatter, iris, and sclera transparency, lens scatter, and fundus scatter, **(B)** Point-spread function (PSF) of the normal human eye according to the standard formulated for the CIE in 1999. When the eye looks at a point source, the actual light distribution spreads out over the full retina. Different domains of this distribution are indicated, dominating different aspects of visual function. The PSF has steradian–1 as unit, and integrates to unity (steradian to be used as variable of integration), **(C)** Log(s) values at 10 as a function of age for a population logarithmic scale, a 0.3 increase in the log(s) value means in fact a 1 means a tenfold increase in straylight.*

And things get slightly more complicated if you want to model the actual visual performance beyond a simplistic "PSF modeling" as illustrated for example by [Patterson et al. 2015](https://doi.org/10.1364/JOSAA.32.000576) (_see below, A/B_), who noticed that:

> "Visual performance was better than predicted, based on a loss of retinal image contrast caused by scattered light, 
> particularly in the mesopic range. Prediction accuracy improved significantly when the expected increase in retinal 
> sensitivity in the presence of scattered light was also incorporated in the model."

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/ios_and_performance.png)

***(A)** (above)  Types of scatter produced by different sizes of particles: Scatter produced by small particles whose size is less than 1/10 the size of the incident wavelength) is principally Rayleigh (A) and produces a homogenous scatter pattern around the particle. For larger particles than the incident wavelength Mie scatter takes place (B and C). The Mie scatter pattern produced by large particles is narrower in forward direction when the particle is larger (C). (below) Methods to evaluate light scatter ([Bohren and Huffman, 1998](http://doi.org/10.1002/9783527618156)). While Mie scatter approximation is only valid for spherical particles of any size,1 Rayleigh approximation can be used only for particles whose size is less than 1/10 the size of incident wavelength. In case of particles whose size is larger than 1/10 the size of the incident wavelength, a geometrical approximation is applied which consist in a combination of both Mie and Rayleigh approximations. With respect to the scatter angle produced by the particles, Mie approximation considers a scatter pattern which is predominantly in forward direction, while Rayleigh is in backward direction. **(B)** Observers’ view of the experimental setup. The functional contrast sensitivity test was carried out on a CRT monitor. The glare source was positioned to the right of the monitor, 10° from fixation. The Landolt C target was presented at three locations, which corresponded to angular eccentricities of 15°, 10° and 5° with respect to the glare source. The three locations were interleaved randomly and the observer’s task was to report the orientation of the gap. The gap size was set at 4′ for foveal targets and 8′ for peripheral targets. The screen luminance was at (A) 1 cd/m2, (B) 2.6 cd/m2 or (C) 26 cd/m2. The task was performed under (A) no glare, (B) low intensity glare: 1.35 lm/m2 or (C) high intensity glare: 19.21 lm/m2. Pupil size was measured continuously and the mean value during the test was used to calculate retinal illuminance. **(C)** Data from both (A) Fig. 4.D and (B) Fig. 6.D are replotted on a linear scale to illustrate more clearly why it is necessary to also consider how the presence of a glare source at low background luminance affects retinal sensitivity to contrast, in addition to the direct changes in the physical contrast of the retinal image through scattered light.*

## Assessment of glare in architectural lighting and as a predictor of driving performance in the elderly

The intraocular light scatter measurement device could be useful in lighting design studies when quantifying glare *in situ* and especially among elderly population that have higher intraocular light scatter?

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/glare.png)

***(A)** Intraocular light scatter in aged population is particularly disabling when driving (see e.g. [van den Berg et al. 2009](https://doi.org/10.3921/joptom.2009.112) and [Ortiz-Peregrina et al. 2020](https://doi.org/10.1371/journal.pone.0227892)), **(B)** It is not always trivial how to even evaluate glare, so you could have a look of the review of current state-of-the-art by [Wienold et al. 2019]() with the basic definitions of architectural lighting glare from [Professional Electricial (2018)](https://professional-electrician.com/technical/the-glare-essentials/), **(C)** Different devices and software for measurement; (above) [LDA LumiDisp Luminance Analyzer](http://www.lumidisp.eu/glare-measurement/) able to carry out [Unified Glare Index (UGR) evaluation](https://www.luxreview.com/2016/10/05/is-that-fitting-ugr19-compliant/), (left-bottom) Raspberry Pi-based luminance meter from [Kruisselbrink et al. 2017](https://doi.org/10.26607/ijsl.v19i1.76), (right-bottom) Veiling glare index measurement with a new yesy system from [Scopatz 2017](https://doi.org/10.1117/12.2262881).*

# Open-Source Hardware

Practiacal low-cost open-source hardware (see e.g. [Pearce 2012](http://doi.org/10.1126/science.1228183), cited by [451 articles](https://scholar.google.com/scholar?um=1&ie=UTF-8&lr&cites=1682268685332266761)) implementation could be inspired for example by

* Monocular focus estimation setup for Augmented and Virtual Reality (AR, VR) applications, using wearable eyetracker for mechanical stability ([Itoh et al. 2017](https://doi.org/10.1109/VR.2017.7892252), below A)

* Hyperspectral iris imaging system (below B) by [Di Cecilia and Rovati 2020](https://doi.org/10.1063/1.5125575), who are using monochrome camera with a monochromator for tunable light spectrum, and who want to avoid Purkinje images on top of iris.

* Smartphone-based imaging system (below C) of the corneal endothelium by [Toslak et al. 2016](http://dx.doi.org/10.1080/09500340.2016.1267815), that used the 2nd Purkinje image to image the endothelial cells (below D).

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/purkinjeImaging_openSourceHardware.png)

***(A)** Overview of our system. (a) A headset with an infrared eye camera and RGB scene camera; a focus chart on a linear rail used in the evaluation. (b) Simplified diagram of the light paths of Purkinje-Sanson (PS) images that occur on the surface of the eye. (c) A close-up eye image that shows the PS images and a typical output image of our detection method tuned for P3 ([Itoh et al. 2017](https://doi.org/10.1109/VR.2017.7892252)), **(B)** Picture of the GS3-U3-32S4M-C camera and illumination holder for bifurcated fibers from monochromator output ( [Di Cecilia and Rovati 2020](https://doi.org/10.1063/1.5125575)), **(C)**  (a) Photographs of the slit lamp microscope (b) and custom-made smartphone adapter ([Toslak et al. 2016](http://dx.doi.org/10.1080/09500340.2016.1267815)), **(D)**  Purkinje images I to IV (a). Images of corneal layers taken at 40× magnification (b) and 40× magnification of the biomicroscope with 6× digital magnification of the smartphone (c). ([Toslak et al. 2016](http://dx.doi.org/10.1080/09500340.2016.1267815))*

Or take inspiration from "Arduino Ophthalmology" and visual neurosciences applications (e.g. [Teikari et al. 2012](https://doi.org/10.1016/j.jneumeth.2012.09.012)):

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/arduino_ophthalmology.png)

***(A)** Pupillary Light Reflex (PLR) study with Arduino-driven illumination by [González et al. 2017](https://doi.org/10.1109/CONIELECOMP.2017.7891817), **(B)** Arduino-based design for low-cost pattern electroretinography (ERG) from [McInturff and Buchser 2015](http://doi.org/10.1515/bmt-2015-0042) (see also [Pradhikari et al. 2019](https://doi.org/10.1016/j.visres.2019.08.007)'s system with Arduino for melanopsin-dependent white noise ERG), **(C)** Arduino used for trigger pulses, with its better real-time performance over the mini PC (NUC), in the low-cost Optical Coherence Tomography (OCT) system by [Kim et al. 2018](https://dx.doi.org/10.1364%2FBOE.9.001232), [Song et al. 2019](https://doi.org/10.1167/tvst.8.3.61)*

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/1d88df8b-545a-4f7c-92c3-a34269bffe55)

_[Zandi et al. 2021: "PupilEXT: Flexible Open-Source Platform for High-Resolution Pupillometry in Vision Research"](https://doi.org/10.3389/fnins.2021.676220)_

And make the optomechanics open-source as well (especially if you have designed the system with Zemax [OpticsBuilder](https://www.zemax.com/products/opticsbuilder) :P). Take inspiration from the projects shown below:

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/OIO.png)

*[Open Indirect Ophthalmoscope (OIO)](https://lvpmitra.com/oio) by L V Prasad Eye Innovations/MIT, built around Raspberry Pi: "We aim to develop a device under $400 which can provide reasonable quality retinal images to clinicians." with the [CAD/Gerber/Solidworks design files available](https://hackaday.io/project/11943-open-indirect-ophthalmoscope)*

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/handheld_raspberry_pi_fundus.png)

*[Wide field of view retinal imaging by handheld fundus camera](https://doi.org/10.1117/12.2510544) by Diego Palacios et al. (2019) from University of Miami.*

![alt text](https://raw.githubusercontent.com/petteriTeikari/spectralLensDensity_purkinjeImages/master/figures/FraunhoferAICOS.png)

*Handheld fundus camera prototypes developed by [https://www.aicos.fraunhofer.pt/en/home.html](Fraunhofer AICOS Portugal) (EyeFundusScope Compact and EyeFundusScope Standard), [David Melo et al. 2019](https://doi.org/10.1007/978-3-030-29196-9_2)*

# Image processing considerations

You in the end would like to design "one-push-of-a-button" device in which the user/operator pushes once a putton, desiderata for the image processing could be:

* automatically find the Purkinje images from the acquired frames (object detection, segmentation, see some YOLO variants if you had the annotation done with [diffgram](https://www.diffgram.com/) for example, otherwise you could try something more open vocabularish first? e.g. [Maalouf et al. (2023): "Follow Anything: Open-set detection, tracking, and following in real-time"](https://arxiv.org/abs/2308.05737), [Yao et al. 2023: "DetCLIPv2: Scalable Open-Vocabulary Object Detection Pre-training via
Word-Region Alignment"](https://openaccess.thecvf.com/content/CVPR2023/papers/Yao_DetCLIPv2_Scalable_Open-Vocabulary_Object_Detection_Pre-Training_via_Word-Region_Alignment_CVPR_2023_paper.pdf) or [Matthias Minderer et al. (2023): "Scaling Open-Vocabulary Object Detection"](https://arxiv.org/abs/2306.09683))

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/f4ac2f0f-fe59-4dff-bfba-0aa781a4c593)

_2D object detection (bounding box) and segmentation (pixel-by-pixel mask) illustration. Image from [Tabarnero et al. 2006](https://doi.org/10.1364/OE.14.010945). Note! How 3rd image is always blurrier, and how 4th image is flipped facilitating the automatic segmentation of the 3rd and 4th Purkinje image._

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/88d8a2c5-e754-4cb9-9ae8-9355b69e61fb)

_[Maquiling et al. 2023: "V-ir-Net: A Novel Neural Network for Pupil and Corneal Reflection Detection trained on Simulated Light Distributions"](https://doi.org/10.1145/3565066.3608690)_

* (optional) pupil segmentation to help alignment if the pupil is blocking the crystalline lens Purkinje images? e.g. some YOLO-derivation for pupil detection and segmentation? 

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/09b7367b-2283-4116-92df-f5247624346d)

_(left) https://github.com/shreyaskorde16/Eye-pupil-segmentation, (right) intersection with the pupil (AcP) and the 1st Purkinje reflection (PI), image from [Pablo Artal](https://pabloartal.blogspot.com/2015/07/achromatic-axis-and-corneal-reflections.html)_

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/0c69830a-aed8-494d-9b6a-e981391f9c15)

_[Maquiling et al. (Nov 2023): "Zero-Shot Segmentation of Eye Features Using the Segment Anything Model (SAM)"](https://arxiv.org/abs/2311.08077)_

## Edge Hardware

Is Raspberry Pi enough to do the object detection/segmentation? Would you want to add the Google Coral USB accelerator? [Intel VINO](https://www.intel.com/content/www/us/en/developer/tools/openvino-toolkit/industry.html)? Or do you wanna build directly on Jetson Nano?

### Nvidia Jetson Nano

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/5c9874b0-a321-487e-bbb6-8c9bc110d6eb)

_~500 USD already with the Nano and RGB + depth camera, [Orbbec Persee N1](https://www.cnx-software.com/2023/12/20/persee-n1-a-modular-camera-computer-based-on-the-nvidia-jetson-nano/)_

If you go for Nvidia-based solution, Nvidia maintains a list of compatible camera modules mitigating some guesswork in the camera selection: [Jetson Partner Supported Cameras](https://developer.nvidia.com/embedded/jetson-partner-supported-cameras)

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/85dafd9f-e9dc-4a68-9db4-1282479ee30e)

For example, E-Con has produced [RGB+NIR cameras](https://www.e-consystems.com/blog/camera/applications/popular-embedded-vision-applications-of-rgb-ir-cameras/) (with [Omnivision ov2312](https://www.ovt.com/products/ov2312/)):

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/ff1544a1-6b55-4d4a-ab38-edd9542195a0)

[Arducam KingKong](https://www.cnx-software.com/2024/03/14/arducam-kingkong-raspberry-pi-cm4-based-edge-ai-camera-with-global-shutter-sensor-myriad-x-ai-accelerator/) – A Raspberry Pi CM4-based Edge AI camera with global shutter sensor, Myriad X AI accelerator

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/223df1e7-01e4-4009-9226-0073a38d80d8)


### Microcontroller (e.g. ESP32)

Or if you want to take the **MCU route**, you could try something on ESP32? e.g. [Memento](https://www.cnx-software.com/2023/12/27/memento-esp32-s3-circuitpython-arduino-programmable-diy-camera-module/) (Priced at $34.95, the MEMENTO Camera Board is now available for purchase on [Adafruit’s website](https://www.adafruit.com/product/5420).)

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/8c4d141c-37b9-4c65-b02a-f5285161f2de)

Or [something cheaper](https://www.smart-prototyping.com/ESP32-Camera-Development-Board-OV2640)

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/1cff31f4-5694-4c37-8315-0e213d9d9c88)

See e.g. 

* [Howard and Irvin 2023: "ESP32: QEMU Emulation within a Docker Container"](https://arxiv.org/abs/2303.10204)
* [TinyML: Machine Learning on ESP32 with MicroPython](https://dev.to/tkeyo/tinyml-machine-learning-on-esp32-with-micropython-38a6)
* [Let Us Create Multiple IoT Device Controller Using AWS, ESP32 And C#](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4431206)
* [ESP32-CAM Camera](https://doi.org/10.1007/978-1-4842-9376-8_11)
* [Performance Evaluation of C/C++, MicroPython, Rust and TinyGo Programming Languages on ESP32 Microcontroller](https://doi.org/10.3390/electronics12010143)
* [TinyML: Analysis of Xtensa LX6 microprocessor for Neural Network Applications by ESP32 SoC](https://arxiv.org/abs/2106.10652)
* [Microcontrollers on the Edge – Is ESP32 with Camera Ready for Machine Learning?](https://doi.org/10.1007/978-3-030-51935-3_23)
* [Spying On The ESP32's GPIO | Hackaday](https://hackaday.com/2024/01/01/spying-on-the-esp32s-gpio/) for some more on the ESP32.

![image](https://github.com/petteriTeikari/spectralLensDensity_purkinjeImages/assets/1060514/dcde38e8-eda2-434f-bd67-200783c1f98c)

_[Revolutionize Your ESP32 Projects with Live GPIO Pin Monitoring!](https://youtu.be/UxkOosaNohU?si=MpSQEVdOMssgAJhF)_