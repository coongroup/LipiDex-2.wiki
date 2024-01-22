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

