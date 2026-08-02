# ADMET-Score-Calculator-for-14-Data-Points
An ADMET Score Calculator based on Guan et al. (2019), giving a value from 0 to 1 for drug likeness.

The Calculator uses 14 out of 18 data points from the 2019 paper, ignoring Carcinogenicity, CYP2C9 substrate, CYP inhibitory promiscuity, and Organic cation transporter protein 2 inhibitor due to unavailability in ADMET Screeners.

Input values range from 0 to 1, being the ratio of how many screeners used give a positive value for drug likeness (e.g. CYP2C19 Inhibitor of ++ from ADMETLab3 & Yes from pkCSM is 0, - and No is 1, +++ and No is 0.5).

Source:
L. Guan et al., “ADMET-score – a Comprehensive Scoring Function for Evaluation of Chemical drug-likeness,” MedChemComm, vol. 10, no. 1, pp. 148–157, 2019, doi: 10.1039/c8md00472b.
