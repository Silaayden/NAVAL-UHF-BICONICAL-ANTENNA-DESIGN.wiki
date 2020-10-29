Welcome to the NAVAL-ULTRA-HIGH-FREQUENCY-UHF-BICONICAL-ANTENNA-DESIGN wiki!






This project describes the design of an ultra high frequency (UHF) naval biconical antenna operating in the 300MHz–500MHz frequency band. The new method for designing an UHF biconical antenna will be given. The antenna was fed internally and the purpose of this design is to make the antenna directive by changing the size and angle of the antenna. The directive antenna design which can be used at low frequencies was provided.

<h2>1. Introduction</h2>

The wideband characteristic antennas are broadly used by some applications wireless systems. [1] The biconical antenna which is mentioned in this project is one of the examples of a wideband antenna. The usage areas of biconical antenna are boat, ships, resorts, hotel, restaurants and campgrounds but our project focused on ship communication. The benefits of the biconical antenna are as follows; radiates and receives all energy equally all directions, antenna provides good all around coverage and receives signals from uncertain directions, antenna has broadband characteristics.[2] The omnidirectional antenna is a group of antenna that radiates equally radio power in all directions perpendicular to an axis which is azimuthal directions, with power varying with angle to the axis which is elevation angle decreasing to zero on the axis. If this graphed in three dimensions, this radiation pattern is frequently described like a doughnut shaped. [3] In this project, the working frequency range of our antenna was chosen as 300 MHz-500MHz which is in the Ultra High Frequency (UHF) . Ultra high frequency refers to the band of electromagnetic radiation with a radio frequency range between 300 MHz and 3 GHz. The UHF radiations are minimum affected by environmental factors. Thus, UHF are usually used for radio transmission, TV and channel broadcasting. Also, UHF have strong directivity.[7] The antenna is portable thanks to this range and we are not in the microwave band at the same time. In this paper, antenna is converted to transmission line and make the calculations by using the smith chart. The Smith Chart is a useful tool for visualizing the impedance of a transmission line and antenna system like a function of frequency. The Smith Charts can be used to improve working principle of transmission lines and their behavior in terms of impedance. Also, it is used to display an physical antenna's impedance and impedance matching.[4] The program used in this project is CST Studio Suite which is a high performance three dimension electromagnetic (EM) analysis software package for designing, optimizing and analyzing EM components and systems. It provides easy design decisions based on simulation results after designing the antenna. [5] While doing research for our project, related projects were found to biconic antenna design. One of them is a biconic antenna project designed by M.A.Khadar Baba and Sneha Talari in 2017. This antenna is designed for the retention of electromagnetic waves in the frequency band of 0.5‐18 GHz by researchers. The biconical antenna is designed and simulated to operate within the specified frequency range with maximum the voltage standing wave ratio (VSWR) 2.5:1 and omnidirectional pattern in azimuth plane. The researchers said that all parameters which are the gap between the cones (g), the conical length (l), the cone height (h), the cone angle (α) and the radius of the cone (r) were taken as variables and optimized to achieve the desired results . All taken parameter is shown figure 1.

<h4>Figure 1. Antenna Parameters[6]</h4>

The values of cone angle (α), the radius of the cone (r) and the cone height (h) were calculated by using trigonometry which is “tan(𝛼/2)=r/h”. The parameters of outer and inner radius of the cone are 10cm and 0.51cm respectively and the height of the cone is 6.5 cm. There is a port between the two cone which is called gap is 0.5 cm and width is also 0.5 cm. The biconical antenna is excited by 50 ohm coaxial connector, this means that the two metallic cones are separated from each other thanks to the gap. As mentioned here, the antenna was fed from the middle part, similar to our project. Using the specified parameters, the antenna is designed by using CST Microwave Studio.[6] The simulation results were validated by the experiments and the fabricated antennas worked with desired range and features. The fabricated antenna shown in figure 1. For the material of the antenna, FR4 material can be used as an example. FR-4 is very cheap material and it has great mechanical properties and it is ideal for a wide range of electronic component applications.[8]

<h4>Figure 2. The Fabricated Biconical Antenna[8]</h4>


<h2>2. Requirements</h2>

• Design via CST Studio Suite 2018
•Radiation pattern test by using Matlab

<h2>3. Materials and Methods</h2>

<h2>3.1. Section for Designing a Biconical Antenna</h2>

In this section, geometric calculations of the dimensions of the biconical antenna are given. The dimensions of the antenna and how these dimensions are calculated are clearly explained. First of all , our antenna system can be reduced to the transmission line, if we assume that we are in the far field region. If the effect of the end caps of the cone is neglected, the finite length biconical antenna can be treated as a transmission line shown in figure 3 having a characteristic impedance Zc, load impedance Zl.
Figure 3. Conversion of Biconical Antenna to Transmission Line
Using the related equations shown below, the impedance value on the line was found, then the load impedance was normalized to 50 Ω. Input Impedance Zi at the input terminals,
Impedance between the current maximums,
𝑋𝑚 and 𝑅𝑚 in the equation 𝑍𝑚 are explained as follows;

Load Impedance ZL is explained as follows,
If 𝛽𝑥=𝜋2 then, 𝑍𝐿 = 𝑍2𝑘 / 𝑍𝑚 . Using the equations mentioned above, Zl = 3.835-15.335j was found [9]. When this value was normalized to 50 Ω, it was found as Zl (normalized) = 0.0767-0.3067j. Now, the problem is finding the length of transmission line , so Smith Chart was used.

<h4>Figure 4. Smith Chart</h4>

The length of the transmission line corresponds to the length of the biconical antenna. The normalized impedance value is the point marked on the smith graph. This point is Zl (normalized) = 0.0767-0.3067j point as mentioned earlier. The length drawn from the center to this point, gives us the radius of SWR circle. The SWR circle is which is shown with red color circle. We need to start at Zl (normalized) point and go clockwise to the generator. The last point is the open circuit point. The starting point is 0.05 λ so the lmin is 0.05 λ which is blue line. Moving from this point towards 0.25 λ , it is seen that the length of 𝑙𝑚𝑎𝑥 indicated by the green line is 0.30 λ. So, transmission line length is 0.3 λ . 0.3 λ is equal to 30 cm.

As mentioned before , the antenna length is equal to the length of the transmission line. Thus the antenna lenght 2l ,was found 30 cm. After the Smith Chart calculations, the length of the transmission line, which is the length of the cone, was determined. As mentioned earlier, the antenna was converted to the transmission line, and after the necessary calculations were made, the transmission line was turned back to the antenna as shown in Figure 5. Using the right side of the equation that matches our line with 50 Ω , the angle value of 66.79 ° was determined.
<h4>Figure 5. The Conversion to Transmission Line </h4>
With the calculations made so far, cone angle and antenna lenght were found. Thus we were able to calculate the radius. After finding the radius R and length L, we calculated the height as h. The height value was calculated with triangular geometry relations as 12.5234 cm. Calculations and results are shown in Figure 6.

<h4>Figure 6. Calculations and Results</h4>

A gap is left between the two cones to feed the antenna. The gap length is 0.3125 cm. The gap between the cone elements was calculated with the reference [6]. In the article mentioned in the reference, the section containing the calculations related to the antenna sizes was examined.

In this part of the article, the gap length was taken as 2.5 mm for a biconical antenna with a length of 12 cm. When the correct proportion was made for the antenna with a length of 15 cm, the gap length was found to be 3.125 mm, that is 0.3125 cm.

<h4>Figure 7. The Calculation of Gap</h4>

The gap length was split into two parts to provide an equal amount of feeding between the two cones. The height of the cone to be used for simulation was calculated, the value of the gap length subtracted from h is the h' value.
<h4>Figure 8. The Calculation of the Cone Height</h4>
After making the necessary geometry calculations, antenna parameters were determined.[10] The first one is radiation pattern which represents the energy radiated by the antenna, our pattern of biconical antenna shown in CST simulation results. The second one is total radiated power which measure of how much power is radiated by antenna. Our total radiated power is approximately 1 kilowatt. Z zero is space impedance and its value is 377 Ω.

<h4>Figure 9. Total Radiated Power</h4>

The third one is radiation resistance, antenna's feed--point resistance which is approximately fifty ohm. If the radiation resistance increases, radiation and power of antenna also increases. Radiation resistance was calculated as 50.0014 Ω. The fourth one is directivity, antenna’s radiation intensity is focused in a particular direction. “Ho” represents the current which was taken one amper as reference. Then directivty was calculated as 2.4 .

<h4>Figure 10. The Formula of Radiation Resistance</h4>

<h4>Figure 11. The Formula of Directiviy</h4>

The fifth one is effective area of antenna which absorbs most of the power from the incoming wave front. Affective ares aproximattely 0.2 𝑚2. Then, voltage and current were calculated using the equations below. Voltage is approximately 314.15 Volts and current is 6.28 A.
<h4>Figure 12. The Formula of Voltage</h4> <h4>Figure 13. The Formula of Current</h4> The sixth one is poynting vector which is a quantity describing the magnitude and direction of the flow of energy in electromagnetic waves. If it was integrated, it gives total radiated power. Poynting vector is 49.99 W/𝑚2.
<h4>Figure 14. The Formula of Effective Area</h4> <h4>Figure 15. The Formula of Poynting Vector</h4>
The last one is effective height of antenna which is height of the antenna's center of radiation above the ground which is 0.3m.
<h4>Figure 16. The Formula of Effective Height</h4>

<h2>3.2 Section for Designing Biconical Antenna with Internal Feeding</h2>
The radiated fields in Section 1 were similar to the radiated fields of the dipole antenna. Radiation was equal in all directions. In this part, our aim was to add directionality to the antenna. In order to ensure the directionality, the situation where the feeding point was inside the antenna was examined. In this case, the radiated fields go from a single surface with 90° and reflect on the opposite surface. In other words, the angle of reflections must change in order to avoid this interference. In the first calculations, the traveling wave method was applied to solve this problem. When traveling wave is used, the phase angle of the current changes, which causes the beam to bend. In this way, interference with the opposite edge does not need to be taken into account. However, radiation occurs in all directions from the corners of the antenna. The radiation in this corner was not taken into account here, so the results were discontinuous and seemed as no radiated fields at outside of the specified limits.
Electric field and magnetic field are determined as 𝐸𝜃 and 𝐻𝜑. Here, 𝐻𝜑. equation was chosen for calculation [11].
𝐻𝜑= 𝐻0𝑠𝑖𝑛𝜃𝑒−𝑗𝑘𝑟𝑟 , 𝐸𝜃= η𝐻𝜑=η𝐻0𝑠𝑖𝑛𝜃𝑒−𝑗𝑘𝑟𝑟
Therefore, magnetic vector potential (A) was found by applying the equivalence theorem over the 𝐻∅ equation accepted in the literature. Equation A here was plotted using Matlab and the results showed us the radiated fields.
<h4>Figure 17. The Flowchart of Equivalence Theorem</h4>

<h2>4. Hardware or Software Design</h2>
<h2>4.1 Software Design</h2>
<h2>4.1.1 Design of Biconical Antenna</h2>
After the geometry and parameter calculations of biconical antenna, design and simulation part of biconical antenna was carried out by using CST Studio Suite 2018. Biconical antenna geometry calculated in previous part is used for designing of 3-dimensional model. They are chosen as cone height=12.5234cm, gap height≅0.3cm, bottom radius=0.206cm and top radius=8.2561cm. Material of biconal antenna is perfect electric conductor (PEC). During the design of the gap, discrete port was added to create a feed point. The discrete port offers possibility to feed the calculation domain with power. Type of discrete port was chosen as S-parameter. This type enables the calculation of the corresponding S-parameters, based on the incoming and outgoing time signals. 3D design of biconical antenna in some different positions and discrete port are seen in figure 18.
<h4>Figure 18. 3D Design of Biconical Antenna</h4>
Interference between antennas are also taken into account in calculations.
<h4>Figure 19. Interference Between Antennas</h4>
If the angle α is less than a certain value, the area radiating from the first antenna will hit and reflect the second antenna. This affects the radiation diagram. Condition for avoiding the interference is; 𝛼> 𝜋2 so θc< 𝜋4 . If this condition is satisfied, there will be no interference between antennas.

Taking this conditional into consideration, the radiated field was calculated on the Matlab. Radiation integral is explained as,

<h2>4.1.2 Design of Biconical Antenna with Internal Feeding</h2>
Interference between antennas are also taken into account in internally feeding calculations.
(a) (b)
(c)
<h4>Figure 20. Interference in the Travelling Wave Dipole Antenna</h4>
To avoid this interference between antennas, similar conditions was used. If the radiaiton angle β is greater than α, radiated wave hits to opposite surface. So, condition 𝛽<𝛼 should be satisfied. Radiation intergral is explained as follow,

<h2>5. Test Conditions</h2>
<h2>5.1 Section Simulation in CST Studio Suite and Matlab</h2>
After that 3D design of biconical antenna had completed, simulation was started. Type of solver was set as time domain solver that can obtain the entire broadband frequency behavior of the simulated device from a single calculation run. Outputs of the simulation are radiation pattern, far field pattern, S-parameters, VSWR at 300MHz, 400MHz and 500MHz.Omni-directional radiation patterns of biconical antenna are seen in figure 21. Azimuth is the top down view of the radiation pattern which is spread out horizontally. As it seen, all of them have same main lobe direction.
(a) (b)
(c)
<h4>Figure 21. Radiation Patterns of Biconical Antenna; (a) 300MHz, (b) 400MHz, (c) 500MHz </h4>

3D far field radiation patterns of the biconical antenna were seen in figure 22. Antenna radiates to all directional equally due to its omni-directional pattern. The expression seen as kR>>1 means that antenna is in far field region. Red areas on the radiation pattern are the most radiated parts. On the green-yellow region, received power and transmitted power of antenna are decreasing as compared to the red region. Directivity and gain parameters at operating frequency range are obtained too. Gain at 300MHz, 400MHz and 500MHz is 1.599dB, 0.7395dB, 0.2411dB respectively.
(a) (b)
(c)
<h4>Figure 22. 3D Far Field Pattern of Biconical Antenna; (a)300MHz, (b)400MHz, (c)500MHz </h4>
Electric field(E-field) and magnetic field(H-field) propagations were also observed for same frequencies. As shown in figure 23, E-field and H-field propagates perpendicular to each other. Upper image represents electric field and bottom images represents magnetic field. On the perimeter of feed point, propagated fields are concentrating.

<h4>Figure 23. Propagation of E-field and H-field at Center Frequenc: 400 MHz </h4> In simulation outputs, S-parameters and VSWR graphs are obtained. S-Parameters represent the input – output relations between ports in an electrical system. S1,1 - S2,2 means reflection coefficient. Resonance frequencies which means power is radiated best are also observed in S1,1 graph [12].As seen in figure 24 S-Parameter graph the lowest reflection coefficient was obtained at 300 MHz which means that accepted and radiated power are the most at that frequency.
<h4>Figure 24. S-Parameter</h4>
The parameter VSWR is a measure that numerically describes how well the antenna is impedance matched to the radio or transmission line it is connected to. VSWR stands for Voltage Standing Wave Ratio and is also referred to as Standing Wave Ratio (SWR). VSWR is a function of the reflection coefficient, which describes the power reflected from the antenna[13]. VSWR values at the range of operation frequency is shown in figure
<h4>Figure 25. VSWR</h4>

<h2>6. Results</h2>
<h2>6.1 Result of Biconical Antenna in Matlab</h2>
Also, by taking into account interfering condition, radiated fields were plotted for different θc
as shown in figure below.
Matlab code is explained as follows;
u = @(teta)+(teta>=0);
l=1;
k=2.*pi./l;
d=l./2;
tetac=pi./(4.5);
teta=0:.01:pi;
er1=exp(j.*k.*d.*cos(teta-tetac)./2).*sin(k.*d.*cos(teta-tetac))./cos(teta-tetac);
er2=exp(j.*k.*d.*cos(teta-pi+tetac)./2).*sin(k.*d.*cos(teta-pi+tetac))./cos(teta-pi+tetac);
er=(er1+er2).*(u(teta-tetac)-u(teta-pi+tetac)); polar(teta,abs(er));
(a) (b) (c)
<h4>Figure 26. Radiated Fields; (a) θc = 40° (b) θc = 30° (c) θc = 20° </h4>

<h2>6.2 Result of Biconical Antenna with Internal Feeding in Matlab</h2>
By using interference condition (𝛽<𝛼) for internally feeding, radiated fields were plotted on Matlab for different 𝛽 and 𝛼 values as shown in below figure.
Mablab code is explained as follows;
u = @(teta)+(teta>=0);
l=1;
k=2.*pi./l;
d=l./3;
teta0=pi./12;
tetac=pi./6;
teta=0:.01:pi;
f1=cos(teta0)-sin(teta+teta0);
f2=cos(teta0)-sin(teta-teta0);
er1=exp(j.*k.*d.*f1./2).*sin(k.*d.*f1./2)./f1;
er2=exp(j.*k.*d.*f2./2).*sin(k.*d.*f2./2)./f2;
er=(er1+er2).*(u(teta-(pi./2)+tetac)-u(teta-(pi./2)-tetac));
polar(teta,abs(er));
(a) (b) (c)
<h4>Figure 27. Radiated Fields; (a) 𝛽 =35 ° 𝛼=40 ° , (b) 𝛽 =65 ° 𝛼=70 °, (c) 𝛽 =75 ° 𝛼=80 ° </h4>
In the previous calculation, the rays reflected from the corners were not taken into account. In this part, the radiating areas are calculated by taking these radiation into account. The radiated fields in the antenna are plotted by using Matlab. In order to analyze these fields, different parameters were changed at each step and the results were examined. 𝜽𝒄= 40° l= 𝛌/𝟐 𝜽𝒄= 66.79° l= 𝛌/𝟐
<h4>Figure 28. Radiated Fields with Increasing Angle</h4>

In the figure shown above,θc was changed by keeping the antenna length(l) constant. As a result of this change, it is observed that when the θc increases, the directivity increases and the radiation spreads to a more distant area. 𝜽𝒄=66.79 ° l= 𝛌/𝟑 𝜽𝒄=66.79 ° l= 𝛌
<h4>Figure 29. Radiated Fields with Increasing Antenna Length</h4>
In the figure shown above, the angle of the antenna length(l) was changed by keeping the θc constant. As a result of this change, it is observed that when the antenna lenght increases, the directivity increases and the radiation spreads to a more distant area. 𝜽𝒄=20 ° l= 𝛌/𝟑 𝜽𝒄=45° l= 𝟐𝛌
<h4>Figure 30. Radiated Fields with Increasing Antenna Length and Angle</h4>
The radiated fields shown on the left in the figure above radiates in all directions equally so it does not show directionality. In the radiated field on the right in the figure, the length of antenna(l) and θc has been increased. As a result, directionality has been obtained but side lobes that are not wanted have been observed also.

<h2>7. Discussions</h2>
In the literature, the aperture of the cone has been calculated as going to infinity, but this has to be finite. Internal feeding studies were carried out to increase directivity at low frequencies which are the main part of our project. Considering the references, radiation in the corners of the finite antenna has not been mentioned, so this point should be considered for studies and calculations. It is suggested to pay attention to this point for future work.
<h2>8. Conclusion</h2>
In this project, biconical antenna was designed with a frequency of 300 MHz-500 MHz, matched with a 50 ohm impedance source. The angle and parameters of the antenna using the corresponding equations was calculated. The length was calculated using a smith chart by turning the antenna into a transmission line. Then, according to the calculated dimensions, biconical antenna was designed and simulated. The radiation diagrams obtained as a result of simulations were appropriate. With the new design, the biconical antenna was fed internally and the radiation pattern of antenna was made directive by changing the size and angle of the antenna. Calculations for internal feeding have been made easier by using traveling wave. At the same time, equivalence theorem was applied by adding the radiation in the corners of the antenna. Calculations and radiated fields were obtained by using Matlab. According to the obtained Matlab results, when the antenna angle is chosen smaller, it is observed that the antenna directivity is very low. The change in antenna length on radiation pattern is more dominant than the change in antenna angle on radiation pattern. Directivity is better observed when the antenna length is chosen as equal or close to the wavelength. When the antenna angle and the antenna length are selected according to these conditions, the omni-directional radiation pattern of biconical antenna is turned into directive radiation pattern.
<h2>9. Acknowledgements</h2>
We would like to thank our supervisor Prof. Dr. Yusuf Ziya UMUL for his guidance and help throughout the project.

<h2>10. References</h2>
[1] Ghalibafan, J. and Hashemi, S. M. Design of an Asymmetric Capped Biconical Antenna for Constant Beam direction over a desired range of frequencies, International Journel of Electronics and Communications, pp. 27-33, 2018.
[2] “What are Biconical Antennas?” everythingRF. 26 July 2017. Access address: https://www.everythingrf.com/community/what-are-bioconical-antennas 
[3] “Omnidirectional Antenna’’ Wikipedia. 28 April 2020. Access address: https://en.wikipedia.org/wiki/Omnidirectional_antenna 
[4] “Smith Chart Basics’’ Microwaves101. 13 June 2020. Access address: https://www.microwaves101.com/encyclopedias/smith-chart-basics 
[5] “CST STUDIO SUITE’’ Simulia. Access address: https://www.3ds.com/products-services/simulia/products/cst-studio-suite/
[6] Baba, M.A.K. and Talari, S. Design and Testing of Biconical Antenna, International Journal of Recent Trends in Engineering & Research, pp.139-144,2017. 
[7] “Ultra High Frequency (UHF)’’Techopedia. Access address: https://www.techopedia.com/definition/9811/ultra-high-frequency-uhf 
[8] “FR-4’’Wikipedia.12 June 2020. Access address: https://en.wikipedia.org/wiki/FR-4
[9] Chatterjee Rajeswari. AntennaTheoryandPractice. (2008): p. 83-84.
[10] Wolff Edward A. Antenna Analysis. (1988): p.93-95.
[11] Balanis Constantine A. Antenna Theory Analysis and Design. Second Edition. (1996): p.442-447.
[12] “Antenna Mutual Coupling” Antenna-Theory. Access adress: http://www.antenna-theory.com/definitions/mutualcoupling.php [13] “VSWR to Return Loss Conversion Table & Formulas’’ electronicsnotes, Access address: https://www.electronics-notes.com/articles/antennas-propagation/vswr-return-loss/vswr-return-loss-conversion-table.php
