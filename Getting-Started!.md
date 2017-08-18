After compiling the program, you may start the GUI application to get a first impression.
Alternatively, you may check the command line interface. 

After converting the data from the different sources to the ODV-CSV format, you can visualize your data with the plotting script.

## GUI
The GUI is written in Java FX and therefore should work similar on every operating system.
The workflow is pretty straight forward:
* Import data from different sources
* Try some processing
* Export data for plotting or other applications

### Import Data
To import data from supported sources follow these steps:
* Go to the "Import" tab
* Click on the checkbox of the respective data source to activate it
* Put the data path to the file containing the data in the text field below the checkbox.
* You can add multiple files by using the ";" as delimiter.
* (Optional) Specify a time frame for the imported data (other data will be droped).
* Click on "Import"

![import-screenshot](https://github.com/OpenDiabetes/OpenDiabetesVault/blob/master/doc/import-screenshot.png)

You can add your own exporter by extending the handleButtonImport method within the MainGuiController class.

### Processing Data
To test processing steps, you have to add the code to the handleButtonProcessing method within the MainGuiController.
After recompilation you can click the "Test Processing" button on the Export tab.

For more structured working we suggest you implement unit tests for your finished processing implementations. Refer to the [respective Wiki page](https://github.com/OpenDiabetes/OpenDiabetesVault/wiki/Unit-Testing) for more thoughts on that.

### Export Data
To import data from supported sources follow these steps:
* Go to the "Export" tab
* Click on the checkbox of the respective exporter to activate it
* Put the data path to the export folder.
* (Optional) Specify a time frame for the exported data (other data will note be written).
* Click on "Export"

![export-screenshot](https://github.com/OpenDiabetes/OpenDiabetesVault/blob/master/doc/export-screenshot.png)

You can add your own exporter by extending the handleButtonExportClicked method within the MainGuiController class.

## CLI
Command line is not available yet.

## Plot
You can visualize data contained in the ODV-CSV by using the plotting script. 
We use python for creating the graphics and some LaTeX files.
With the pdflatex compiler you can create reports from the generated files.

```
cd plot/dist/plot
rm -rf ./out
mkdir out
./plot -h
./plot -f /PATH/TO/YOUR/FILE -d -l -o ./out
cd out
pdflatex report.tex
```