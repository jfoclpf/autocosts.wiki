### Purpose
This calculator allows users you to find the true cost of owning a car. It will normally give them a good estimate of what they really need to spend to afford owning and running a car. As the motor bills come in at different points over the year, it's often difficult to really appreciate the total spend on cars. The test version is found at [http://autocosts.org/XX](http://autocosts.org/XX)

The project is optimized for a web-based version, but it can be easily adapted to other platforms. It can be forked as well only for one specific language taken from the folder _country_files_ in which we find the [php files translations](https://github.com/jfoclpf/autocosts/tree/master/country%20files) for more than 20 languages/countries. 

### Databases
The connections to databases, in a off-line option is also easy to adapt, changing only few lines of code, in the function _submit_data()_ called when the user clicks the Run button. 

### Output charts
The colourful charts are taken from [Google Charts](http://developers.google.com/chart/), so if you'd like to have them off-line or in other platforms you must find other solutions, like hosted charts platforms. The drawing of the charts are in the _drawChartsResult()_ function. To remove the charts simply remove the correspondent divs whose ids are _chart_div_ and _graph_div_ in the file **i.php**

### Get a pure JS/HTML version
The back-end of the project is purely Javascript, though the middle-end and user-end uses a lot of php, mainly for the translated words got from the translation files.

An easy way to get a pure HTML/JS version of the project for a certain language might be simply surfing to the country version of the site **http://autocosts.org/XX** where XX is the 2-letters country code, and obtain the generated HTML/JS code, using a browser like Firefox, pressing CTRL-U.

Any question report an issue!
