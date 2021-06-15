## Coordinator Extraction Application
This is an application to extract coordinates for an automatic drilling machine.
![Coordinator Extraction Application](https://github.com/Rohit-Mardane/Technical-Documentation-Samples/blob/gh-pages/PPT02.png)
### Detailed Overview
Basically, the application helps in positioning the attachment (with a target object) of the automatic drilling machine to drill a hole at the location selected on the screen. It uses TTL logic for commissioning extraction.
### Example
"It is a CAD/CAE application, where user can directly drill a hole on the actual object by simply clicking on the CAD model displayed on the screen in the Coordinate Extraction Application.
|This could provide user understanding of [how to extract coordinate](https://www.geeksforgeeks.org/displaying-the-coordinates-of-the-points-clicked-on-the-image-using-python-opencv/) on the screen|
---|

## How to configure the automated attachment with the Coordinator Extraction Application
The automated attachment needs to be configurated with the application to successfully drill the hole on the object mounted on the attachment. Once it is configured, the application will be ready to pull the CAD image and mark the location that needs to be drilled.

## Prerequisite
Before configuration, ensure the application is installed on the laptop or computer and the USB port is assigned to the TTL connector.

## Procedure

Configuration of the attachment to the application is simple, follow the steps below to configure your laptop or computer directly to to the automated attachment

1. Connect the TTL connector to the assigned USB port of the computer or laptop (red indicator will turn On).
2. Open the Coordinator Extraction Application.
3. Check if the Output console of the interface shows 'Processing'.
4. Wait until 'Processing' will convert to 'Ready' (max. one-minute delay).

As a result, the automated attachment has been configured successfully with the Coordinator Extraction Application, the TTL connector indicator will turn from red to green, and the application is ready to load the CAD Image.

## Related Information

See also, [Details of automated attachment for positioning bed of drilling machine.](https://github.com/Rohit-Mardane/Technical-Documentation-Samples/blob/gh-pages/DESIGN___FABRICATION_OF_AUTOMATED_ATTACHMENT_FOR_POSITIONING_BED_OF_DRILLING_MACHINE_WITH_RESPECT_TO_CAD_MODEL_ijariie2773%20(2).pdf)
