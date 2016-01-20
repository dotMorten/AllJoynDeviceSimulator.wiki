## Help

The app simulates standard AllJoyn light bulbs. Use this for testing your AllJoyn apps. The app itself doesn't "do" anything besides showing the state of the virtual bulbs. You will need to use an AllJoyn Lighting client to change the state.

Read more about AllJoyn on Windows here: https://ms-iot.github.io/content/en-US/win10/AllJoyn.htm


#### Suggested client apps:
- [Microsoft IoT Explorer](https://www.microsoft.com/store/apps/9nblggh6gpxl)
- [LIFX](http://www.microsoft.com/en-us/store/apps/lifx/9nblggh367vj)
   - In settings, click "Enable AllJoyn" to display all the AllJoyn bulbs on your network including the simulated ones.
- [Higgns](http://higgns.com/) - AllJoyn IoT Controller for your Amazon Fire TV Stick

#### Other resources
- [Philips Hue AllJoyn Bridge](https://github.com/dotMorten/AllJoynPhilipsHueDSB) - Exposes your Philips Hue bulbs as AllJoyn light bulbs.
- [AllJoyn Lighting Controller for Windows IoT Core](https://github.com/dotMorten/AllJoynLightingController) - An implementation of the AllJoyn lighting controller service (grouping, scenes, presets etc)
