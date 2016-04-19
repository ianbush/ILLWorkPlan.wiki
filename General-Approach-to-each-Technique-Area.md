These are the approximate steps required for any technique area.

* Understand the workflow in LAMP. Talk to computing group and instrument scientists to understand how the workflows work, including any shortcomings.
* Understand the workflow in Mantid. System tests is a good place to start for these, then existing members of the Mantid team will need to be identified for more details or examples of different workflows.
* Understand what is going on under the hood in Mantid. It will be important to understand the process of any workflows in Mantid. This will help identify any changes required for the ILL.
* Demos of the runs in Mantid should be shown back to the instrument scientists. In this way they can help identify any potential shortcomings or issues with Mantid.
* Find the new features that ILL will require in Mantid. This will require clarification with instrument scientists as well as other members of the Mantid team, to try and avoid implementing any features that already exist.
* Implement features required in Mantid. This should be done in close collaboration with instrument scientists to ensure the new techniques are implemented correctly. The focus here would be implementing the algorithms, not adding the GUI.
* The Mantid results will need to be verfied. These will most likely normally be done against LAMP. Any large discrepancies should be understood, and the correct behaviour determined.
* Add a GUI interface if desired, and work on any other usability issues.
