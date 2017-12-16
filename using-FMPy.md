# Installation
Install Python (tested with 3.5.4)

then `python -m pip install --upgrade fmpy lxml numpy requests matplotlib`

# Run
`python -m simulate Blinking.ssp --show-plot  --stop-time 10`

Blinking.ssp is a zip file containing an xml 'SystemStructure.ssd' and related FMUs (in resources subdirectory)

```<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<SystemStructureDescription xmlns="http://www.pmsf.net/xsd/SystemStructureDescriptionDraft" version="Draft20170606" name="Blinking">
    <System name="Blinking">
        <Elements>
            <Component name="Switch" source="resources/BooleanPulse5.fmu" type="application/x-fmu-sharedlibrary">
                <Connectors>
                    <Connector name="y" kind="output"/>
                </Connectors>
            </Component>
            <Component name="Raspberry" source="resources/RaspberryPi GPIO Simulator.fmu" type="application/x-fmu-sharedlibrary">
                <Connectors>
                    <Connector name="GPIO 2" kind="input"/>
                    <Connector name="GPIO 1" kind="output"/>
					<Connector name="GPIO 3" kind="output"/>
                </Connectors>
            </Component>
        </Elements>
        <Connections>
            <Connection startElement="Switch" startConnector="y" endElement="Raspberry" endConnector="GPIO 2"/>
        </Connections>
    </System>
</SystemStructureDescription>
```



This description tell to fmpy.ssp module used by simulate.py how to link defined FMU (BooleanPulse5.fmu and RaspberryPi GPIO Simulator.fmu). then it will start the simulation.
Files used for this simulation can be found here : [https://github.com/RaspInLoop/RaspInLoop.github.io/tree/master/DownloadArea/SSP](https://github.com/RaspInLoop/RaspInLoop.github.io/tree/master/DownloadArea/SSP)