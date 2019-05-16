
***
Welcome to the SOC_Model wiki!
It's been a while since I've worked in Markdown so this will get better in time. 

# General Project Summary


***
# Current Status
## Abilities (The Good)
* No mistakes yet. That will end.
## Known Bugs (The Bad)
* Nothing Exists yet. That's Bad.
## WIP (The Ugly)
* I need to re-learn how to update and download python packets and stuff. My previous code from December used tkSimpleDialog, which apparently doesn't work in this version of Python any more??? Clearly I'm not a real programmer because this minor kind of thing gives me stress.
* Because SPyder doesn't allow you to look at output if it's inside of a "sub" program, I instinctively hate them... Is there a way to debug or write initial code where you can inspect the objects? This is a major bummer. 
***
# Project Goals and Aspirations
## **Goal 1:** Generate OCV curves, to Compare to Papers
I want to have a repository of Nernst/Arrhenius parameters (etc) for each on an expandable list of electrodes, which I can call up and generate that OCV curve (In a given Electrolyte I suppose?) and print it as a CSV file and as a PNG image, to look at and validate it. _For this project, I will convert all the curve info to a single Reference Electrode (Probably vs Li/Li^+) and then maybe also have an input before printing to switch the Ref Voltage._
Electrodes of Interest (Which I can find info / Papers on)
* **Anodes:** Graphite(Li^^+), TPO(Li^^+), NTP(Li^^+), Pb/Pb^+^2
* **Cathodes:** LMO(Li^+), LNO(Li^+), LCO(Li^+), PbO~2/Pb^+^2
* **Reference Electrodes:** Li/Li^+ (Baseline), SHE, SCE, Hg/HgSO~4, Zn/ZnCL, HER/OER on Pt

##  **Goal 2:** Combine OCV Curves to build battery cell
It's almost easy as it sounds. Use theoretical 1/2-cells and loading amounts to combine two electrodes into a single curve. Unfortunately the curves above 

 


