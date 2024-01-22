# Overview

Library Generator allows you to create lipid spectral libraries with **in silico** fragmentation. 

 
Library Generator has several key features: 
1. Libraries are generated are in `.msp` file format, and are compatible with other mass spectrometry software such as MS-DIAL.
1. Create MSn fragmentation trees for your lipid classes. 
2. Define whether a fragment is needed to reach a certain level of identification confidence and writes this to the final .msp library file(see Fragmentation Rules tab) 




-----


# Select Library Tab

Create new libraries here.

New libraries start from the default template files found under the Resources/LibraryTemplates directory of your LipiDex 2 download.


-----

# Backbones tab

Define backbones with a chemical formula here. 

Backbones are the starting point for building your lipid class. They are typically a chunk of your lipid that is not fragmented during your MSn activation. 

The typical backbones are Glycerol (C3H5), Sphingoid (C3H2) and Sterol (C27H45). 

Notice that the glycerol backbone is defined without any oxygens. You can define it to include the oxygens (C3H5O3), however you will have to define your fatty acyls as having one less oxygen, and in the fragmentation rule you will have to ensure correct stoichiometry so that the oxygen is lost as well. Overall, it is much more convenient to define the glycerol without any oxygens as C3H5. 

You can define any backbone, and even create one with an empty Chemical Formula. In this case, it will be merely a connecting piece between your moieties and your headgroup.

-----

# Adducts tab


-----

# Glycan and peptide headgroups tab

Use this tab to define biopolymer groups to include in the lipid. These classes will be included in the final fragmentation in the lipid's `.msp` entry.

-----

# Fatty acids tab

Define your fatty acyl, fatty alkyl, and any other kind of substituent moiety here. 

These classes will be iterated over through the full combinatorial space. 

-----

# Lipid Classes tab

This tab combines all the lipid moieties that you defined in the Backbones, Adducts, Biopolymer and Fatty Acids tabs into a final lipid class definition.

1. First give your lipid class an abbreviation and a full class name. 
2. Define the headgroup chemical formula, if applicable. You can construct your lipid class with no headgroup if it doesn't make sense to include one.
3. Define the adducts you want to have in your lipid class using the checkboxes to the right.
4. 

