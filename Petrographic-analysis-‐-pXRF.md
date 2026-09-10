# X-rays fluorescence analyses with portable instrumentation (pXRF) on the objects and on the samples
XRF is a powerful analytical technique in archaeometry, as it provides qualitative and semi-quantitative elemental data in a fully non-destructive way. 
Portable XRF instruments are widely available and are versatile [Liritzis & Zacharias 2010, Shackley 2012, Tykot 2016, Bezur et al 2020]: they can be used to identify pigments based on their key-elements [Fontana et al 2014, Galli and Bonizzoni 2014], to study glass composition and colouring technology [Adlington and Freestone 2017, Blair 2022], to assess ancient ceramics [Forster et al 2011, Hunt and Speakman 2015, Tanasi et al 2017], to study metallic [Mattiello et al 2024] and stone artifacts [Grave et al 2012, Barbera et al 2013, Occhipinti et al 2021]. 
Within the Crossreads project, pXRF has been widely applied to both the stone supports and the applied paint for the characterization of the pigments.

Due to the nature of the interactions between X-rays and matter and to technical limitations, XRF carried out during this project yielded semi-quantitative data for elements Z>13 (no information on Mg or Al), which was obtained through dedicated standards.

## Spectra acquisition
A Bruker Tracer IV-SD was used, with a Rh-target X-ray tube, Pd slits and a Silicon Drift Detector. The instrument was alternatively mounted on a tripod, mounted on its support for the analysis of small fragments, or held by hand, and either battery-operated or connected to the power, according to the specific measurement site, to optimize data acquisition. 

In order to account for the intrinsic variability of rocks, multiple areas were selected on each object, aiming at three analyses per homogeneous area. On each selected area, two spectra were collected (60 s livetime) in air: 
* 15 kV and 35 μA for 14<Z<26, with no filter and vacuum applied within the measurement head, 
* 40 kV and 17 μA for Z>19, with a 304.8 μm aluminium + 25.4 μm titanium filter.
For pigment traces, only the latter was used, as the expected key elements all have Z>20, and data compared with the stone support.

All the analysed areas (coded by either letters or numbers: 1=a, 2=b, 3=c, etc) have been described and gathered in a digital logbook (Excel spreadsheet), where the first column represents the ISic number of the inscription. The description contains the colour of the studied area and its location, separated by a comma.

## Spectra naming
All acquired spectra have been (re)named following this structure:
MK-ISic00000X-a or MK-ISic00000X-1 for analyses with the low Z elements settings;
t-ISic00000X-a or t-ISic00000X-1 for analyses with the high Z elements settings.

## Spectra processing
### PyMCA
According to the analytical settings used for spectral acquisition (MK or t), batch processing has been carried out in PyMCA [Solé et al. 2007] using adjusted configuration files for the Bruker Tracer IV-SD, and considering calcite as the matrix (most of the studied samples are carbonatic rocks, either sedimentary or metamorphic).
### crossreads-petrography
In order to process some thousands of spectra, the present project was developed.
The mass fractions of selected elements provided by PyMCA were further treated in order to obtain, for each analysed area:
* oxides as weight percentages, corrected based on standards of known composition (through calibration curves)
* elements as concentrations (ppm), corrected based on standards of known composition (through calibration curves)
in the form of a unified table.

For high Z elements that are not present in the standards, the following assumptions have been made, to at least estimate their presence in the samples:
* Cu (Z=29) uses the same calibration curves of Ni (Z=28)
* As (Z=33) uses the same calibration curves of Zn (Z=30)
* Au (Z=79) and Hg (Z=80) use the same calibration curves of Pb (Z=82).
For high Z elements that are present in concentrations beyond those of the established calibration curves (higher than the upper threshold), the values have been calculated anyways, but a warning is displayed in the output. 
Moreover, averages of analyses acquired on homogeneous areas for a single inscription, as defined in the logbook by their description, have been calculated.

## References
 
* Adlington, Laura W., and Ian C. Freestone. "Using handheld pXRF to study medieval stained glass: A methodology using trace elements." MRS Advances 2.33 (2017): 1785-1800. https://doi.org/10.1557/adv.2017.233
* Barbera, Giovanni, et al. "Nondestructive analyses of carbonate rocks: applications and potentiality for museum materials." X‐Ray Spectrometry 42.1 (2013): 8-15. https://doi.org/10.1002/xrs.2425
* Bezur, Anikó, et al. Handheld XRF in cultural heritage: a practical workbook for conservators. Getty Conservation Institute, 2020. https://www.getty.edu/conservation/publications_resources/pdf_publications/pdf/handheld-xrf-cultural-heritage.pdf
* Blair, Elliot H. "pXRF Analysis of Heritage Glass." (2022). https://doi.org/10.1039/9781839162695-00400
* Fontana, Dorotea, et al. "Historical pigments characterisation by quantitative X-ray fluorescence." Journal of Cultural Heritage 15.3 (2014): 266-274. https://doi.org/10.1016/j.culher.2013.07.001
* Forster, Nicola, et al. "Non‐destructive analysis using PXRF: methodology and application to archaeological ceramics." X‐ray Spectrometry 40.5 (2011): 389-398. https://doi.org/10.1002/xrs.1360
* Galli, A., and L. Bonizzoni. "True versus forged in the cultural heritage materials: the role of PXRF analysis." X‐Ray Spectrometry 43.1 (2014): 22-28. https://doi.org/10.1002/xrs.2461
* Grave, Peter, et al. "Non-destructive pXRF of mafic stone tools." Journal of Archaeological Science 39.6 (2012): 1674-1686. https://doi.org/10.1016/j.jas.2011.11.011
* Hunt, Alice MW, and Robert J. Speakman. "Portable XRF analysis of archaeological sediments and ceramics." Journal of Archaeological Science 53 (2015): 626-638. https://doi.org/10.1016/j.jas.2014.11.031
* Liritzis, Ioannis, and Nikolaos Zacharias. "Portable XRF of archaeological artifacts: current research, potentials and limitations." X-ray fluorescence spectrometry (XRF) in geoarchaeology (2010): 109-142. https://doi.org/10.1007/978-1-4419-6886-9_6
* Mattiello, Sara, et al. "Application of handheld/portable spectroscopic tools to the identification, inner stratigraphy and mapping of archaeological metal artefacts." Journal of Physics: Photonics 6.3 (2024): 035005. https://doi.org/10.1088/2515-7647/ad46a7
* Occhipinti, Roberta, et al. "Chemical and colorimetric analysis for the characterization of degradation forms and surface colour modification of building stone materials." Construction and Building Materials 302 (2021): 124356. https://doi.org/10.1016/j.conbuildmat.2021.124356
* Shackley, M. Steven. "Portable X-ray fluorescence spectrometry (pXRF): the good, the bad, and the ugly." Archaeology Southwest Magazine 26.2 (2012): 1-8. https://www.archaeologysouthwest.org/pdf/pXRF_essay_shackley.pdf
* Solé, Vincente Armando, et al. "A multiplatform code for the analysis of energy-dispersive X-ray fluorescence spectra." Spectrochimica Acta Part B: Atomic Spectroscopy 62.1 (2007): 63-68. https://doi.org/10.1016/j.sab.2006.12.002
* Tanasi, Davide, et al. "Provenance study of prehistoric ceramics from Sicily: A comparative study between pXRF and XRF." Open Archaeology 3.1 (2017): 222-234. https://doi.org/10.1515/opar-2017-0013
* Tykot, Robert H. "Using nondestructive portable X-ray fluorescence spectrometers on stone, ceramics, metals, and other materials in museums: advantages and limitations." Applied spectroscopy 70.1 (2016): 42-56. https://doi.org/10.1177/0003702815616745