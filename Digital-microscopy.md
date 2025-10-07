# Digital microscopy on objects and samples
Digital microscopy with a USB-powered portable device is a powerful tool for documenting both rocks and paint on archaeological objects [Bourgeois 2014, Gasanova et al 2018, Brøns 2020, Aggelakopoulou and Bakolas 2022]. 
Nevertheless, for the minero-petrographic characterization of rocks, thin sections are used extensively [Reedy 2006], but their preparation requires the removal of a small fragment, which is not always possible when dealing with cultural heritage materials. 
Digital microscopy, although not able to identify the minerals, appears as a powerful tool for measuring grain size and to visualize grain boundaries and triple points (especially useful for marbles identification [Antonelli and Lazzarini 2015]), as well as to identify biogenic grains in sedimentary rocks. 

Digital images have been the object of study for a while now concerning Deep Learning, Machine Learning and Artificial Neural Networks, but these advanced methods seems to be applied on thin-section optical microscopy digital images [Hofmann et al 2013, Csorba et al 2017, Csorba et al 2018] or on macroscopic digital images (5-10cm) [De Luca et al 2021, Triantafyllou et al 2021]. 
In parallel to this, new approaches are being tested for using calibrated digital images to extract chemical and mineralogical information on the pigments [Saez-Hernandez et al 2022], but so far not on micro-photographs.

## Image acquisition
Two digital microscopes were available during Crossreads:
* DinoLite AM7915MZTL, 10× to 140×, illumination with 8 white LEDs, with polarizer
* DinoLite AM4115T-JV, 20× to 220×, illumination with 940nm or 400nm LEDs.

The first one was used in situ with magnification of ca. 35× and 70× (with a field of view of ca. 11mm and 5mm width, respectively), and in the lab up to 100× (ca. 4mm width). The use of the polarizer proved particularly helpful in the visualization of grain boundaries and microscopic features on polishable stones.
The UV-IR one was used in situ with comparable settings. It allowed highlighting of rock features and to provide additional information on the red pigments present by considering their reflectance response to different radiation [Cosentino 2014].

Although the DinoLite microscope software allows one to insert a scale after calibration, preliminary tests proved inconsistent, and the calibration time-consuming while being on site. Images were acquired at set magnifications as defined by positioning the microscope at a fixed distance from the surface using the provided caps and tubes, and photographing the scalebar as a reference.

## Image processing
One of the most relevant issues when comparing images with published ones is the scale. The "Image Resizer" utility of Microsoft Power Toys was used to modify the width of the image so that its real size corresponds to the field of view. 
The obtained real-sized images are then easier to process in terms of measuring the grain size, and they speed up internal comparisons among the digital microscopy images and with those obtained on thin sections. Moreover, the width information is maintained as well in the filename.
The grain size has been measured and reported in the appropriate column of the spreadsheet in mm. This value is used as input for the MGS tool in crossreads-petrography.

## Image naming
Selected images have been renamed to include the width information, ISic number, acquisition settings and a sequential number. 
* Prefix: composed of 5 digits, as micrometers
> - 02500_ means that the image is 2.5mm wide (the resized image is actually 25cm wide to maintain resolution) 
* Suffixes (2 letters):
> - PP = dinolite microscopy with parallel polarizer 
> - CP = dinolite microscopy with cross polarizer 
> - IR = dinolite microscopy (infrared)
> - UV = dinolite microscopy (ultraviolet)
> - PN = optical microscopy with parallel nicols
> - CN = optical microscopy with cross nicols

03890_ISic00000X-PP-1, for example, is the filename of an image acquired on ISic00000X without the polarizer (parallel polarizer) which shows an area 3.89mm wide. The same area observed with the polarizer would be named 03890_ISic00000X-CP-1.

## References
* Aggelakopoulou, Eleni, and Asterios Bakolas. "What were the colors of the Parthenon? Investigation of the entablature's cornice blocks." Journal of Archaeological Science 140 (2022): 105553. https://doi.org/10.1016/j.jas.2022.105553 
Antonelli, Fabrizio, and Lorenzo Lazzarini. "An updated petrographic and isotopic reference database for white marbles used in antiquity." Rendiconti Lincei 26.4 (2015): 399-413. https://doi.org/10.1007/s12210-015-0423-4
* Bourgeois, Brigitte. "Introduction. Étudier et conserver la polychromie antique. Vidéo-microscopie et archéologie de la surface." Technè. La science au service de l’histoire de l’art et de la préservation des biens culturels 40 (2014): 3-7. https://doi.org/10.4000/techne.2948
* Brøns, Cecilie, et al. "The rarest blue: An exceptional find of lapis lazuli in the polychromy of a funerary portrait from ancient Palmyra." Archaeometry 62.3 (2020): 506-520. https://doi-org.ezproxy-prd.bodleian.ox.ac.uk/10.1111/arcm.12533
* Cosentino, Antonino. "FORS spectral database of historical pigments in different binders." e-Conserv. J 2 (2014): 54-65. https://dx.doi.org/10.18236/econs2.201410
* Csorba, Kristóf, et al. "GrainAutLine: an Environment for Semi-Automatic Processing of Marble Thin Section Images." Periodica Polytechnica Electrical Engineering and Computer Science 61.4 (2017): 305-311. https://doi.org/10.3311/PPee.10890
* Csorba, Kristóf, et al. "GrainAutLine–a Supervised Grain Boundary Extraction Tool Supported by Image Processing and Pattern Recognition." The XI International Conference of ASMOSIA. University of Split, Arts Academy in Split, 2018. https://doi.org/10.31534/XI.asmosia.2015/04.01
* De Luca, Raffaella, et al. "RecoStones: A new tool to identify Calabrian stone materials through image processing." Geoheritage 13.2 (2021): 41. https://doi.org/10.1007/s12371-021-00564-w
* Gasanova, Svetlana, et al. "Non-destructive in situ analysis of polychromy on ancient Cypriot sculptures." Archaeological and Anthropological Sciences 10.1 (2018): 83-95. https://doi.org/10.1007/s12520-016-0340-1
* Hofmann, Peter, et al. "Marble provenance designation with object based image analysis: State-of-the-art rock fabric characterization from petrographic micrographs." Earth Sci 106.2 (2013): 73-82. https://doi.org/10.5242/iamg.2011.0284 
* Reedy, Chandra L. "Review of digital image analysis of petrographic thin sections in conservation research." Journal of the American Institute for Conservation 45.2 (2006): 127-146.https://doi-org.ezproxy-prd.bodleian.ox.ac.uk/10.1179/019713606806112531
* Saez-Hernandez, Roberto, et al. "A smartphone-based innovative approach to discriminate red pigments in roman frescoes mock-ups." Journal of Cultural Heritage 58 (2022): 156-166. https://doi-org.ezproxy-prd.bodleian.ox.ac.uk/10.1016/j.culher.2022.10.003
* Triantafyllou, Antoine, et al. "Optimizing multiple non-invasive techniques (PXRF, pMS, IA) to characterize coarse-grained igneous rocks used as building stones." Journal of Archaeological Science 129 (2021): 105376. https://doi.org/10.1016/j.jas.2021.105376 
