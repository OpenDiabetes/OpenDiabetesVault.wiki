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
* Click on "Import"

![import-screenshot](https://github.com/OpenDiabetes/OpenDiabetesVault/blob/master/doc/import-screenshot.png)

### Processing Data
To test processing steps, you have to add the code at the MainGuiController.java file, inside the handleButtonProcessing method.
After recompilation you can click the "Test Processing" button on the Export tab.

### Export Data
![export-screenshot](https://github.com/OpenDiabetes/OpenDiabetesVault/blob/master/doc/export-screenshot.png)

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