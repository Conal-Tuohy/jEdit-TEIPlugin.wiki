Welcome to the jEdit-TEIPlugin wiki!

The TEI Plugin is an add-on which provides support for working with TEI in jEdit.

# Installation

To install the plugin, open the Plugin Manager from jEdit's **Plugins** menu, switch to the **Install** tab, and select the **TEI** plugin in the list of plugins. Click the **Install** button to install. 

The plugin may prompt you to install an updated TEI package, which is a set of sample documents and schemas published by the TEI Consortium. The package downloads and installs automatically.

Note: to use the TEI Plugin you will need to also install the XML Plugin. If you already had the XML Plugin installed, you will need to ensure you have updated it to at least version 3.0.8. To update the XML Plugin, use the **Update** tab in jEdit's Plugin Manager window.

Once you've installed the TEI Plugin, you can access its various functions by opening jEdit's Plugins menu and choosing the TEI submenu. We recommend opening the TEI Plugin's toolbar, and docking it to the top of the screen, for maximum convenience. To open the toolbar, select "TEI" (the top menu item) from the "TEI" submenu. To dock the toolbar, click the downward-pointing arrow in the top left of the toolbar, and select "Dock at top". The toolbar window will appear at the top of the jEdit window. To expand the toolbar, click the "TEI" button on the toolbar window.

# Features

One major feature of the new TEI plugin is that it takes benefit from the “oXygen XML Editor frameworks for TEI” package developed and maintained by the TEI Technical Council (https://github.com/TEIC/oxygen-tei). Initially created for Oxygen but not limited to it, this package bundles together various customisations of the TEI schema, boilerplate files for these customisations, and the TEI stylesheets. The main advantage of using this package is that there is no extra workload for the TEI Council, and we hope that this will inspire other TEI-aware tool developers to use this very convenient system.

The latest version of the oXygen package is embedded in the TEI plugin, and we have implemented an update mechanism: when a new version of the package is released by the Technical Council, it is downloaded and updated automatically, if the user agrees to the update. In the plugin options, the user can choose to update automatically or not, and specify the URL of the package to download.

## Templates

The templates allow the user to instantly create boilerplate files corresponding to the most common customisations of the TEI schema (see fig. 1 & 2 below).

![Fig. 1](https://github.com/Conal-Tuohy/jEdit-TEIPlugin/blob/master/image/fig1.jpg)
Fig. 1: New TEI file - menu

![Fig. 2](https://github.com/Conal-Tuohy/jEdit-TEIPlugin/blob/master/image/fig2.jpg)
Fig. 2: New TEI file - TEI Lite boilerplate

## Schema validation - XML Processing instructions

Thanks to the bundled TEI schemas, a TEI file can be validated against its TEI schema (fig. 3). The validation is made against the local versions of the RelaxNG schemas, which means the plugin can be used to work when there is no network connection - a situation which may occur during workshops with students.

![Fig. 3](https://github.com/Conal-Tuohy/jEdit-TEIPlugin/blob/master/image/fig3.jpg)
Fig. 3: Validation - the <toto> tag is not allowed in TEI!

A new and important development of our project is that our upgraded version of the jEdit XML plugin is now able to parse and validate an XML file according to the XML processing instructions embedded in the file. 

## Schema-aware tag suggestion / completion

Another advantage of the bundled schemas in the TEI-aware suggestion of allowed tags as soon as the user types an opening pointy bracket (see fig. 4 below)

![Fig. 4](https://github.com/Conal-Tuohy/jEdit-TEIPlugin/blob/master/image/fig4.jpg)
Fig. 4: schema-aware suggestions in a TEI Lite file

We added another feature, allowing the users to first select a passage of text, and wrap it in a TEI tag (fig. 5). Selecting a passage of text and clicking on “XML insert” in the TEI toolbar opens a dialog box, where the user can select a tag among those allowed at this particular place.

![Fig. 5](https://github.com/Conal-Tuohy/jEdit-TEIPlugin/blob/master/image/fig5.jpg)
Fig. 5: Wrapping the selected text in a TEI tag

