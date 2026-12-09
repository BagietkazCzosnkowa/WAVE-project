WAVE is a project to make a POC of Water Autonomous Vehicle Ecosystem, possible system of ASVs *(Autonomous Surface Vehicles)* and surrounding hardware and software to provide affordable, scalable and user-friendly tools for marine scientists for big-scale data collection objectives. 

The POC is meant to be composed of three main sections, ASVs, WMCP and WIC.

ASV would be responsible for real data collection. It has to be affordable and reusable, be able to work in fleet, and communicate with WMCP.

WMCP full name is WAVE Mission Control and Planning. It's should be capable of planning waypoints for each of the ASV-s in fleet, collect and analyze telemetry, react to sudden events, and in some of them, command ASV to make a specific action or even re-plan their waypoints and send them to overwrite current mission plan. 

WIC full name is WAVE Interoperability Converter. It would convert data from internal WAVE format to other, popular in marine sciences formats, with possibility to, user-friendly, change formatting and metadata of specific file. 

Main workflow looks like: WMCP plans mission -> ASV collects data -> WIC formats them to useful format. 

Target operational area of WAVE POC is freshwater lakes, with good to ideal weather conditions, which are deeper then 30 cm. 

Basic units system used in whole project will be SI, with exception for millimeter, aside meter.

