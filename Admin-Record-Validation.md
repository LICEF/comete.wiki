This page contains 2 panels:

* Configuration
* Visualization

In the Configuration panel, a list of supported application profiles is shown.

![Administration Record Validation Configuration](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminRecordValidationConfiguration.png)

Each time that a metadata record is imported to Comète, the system validates if it is compliant to the checked application profiles of this page.  If no application profiles are checked, no validation is performed.  

When a metadata record passes the test, it is marked as valid.  If it does not pass the test, it is marked as invalid and an error report is produced and stored.

The Visualization page shows the results of the validation process:

![Administration Record Visualization Configuration](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminRecordValidationVisualization.png)

The screen is divided in 4 sections:

* List of resources and validation results
* Visualization options
* XML metadata record
* Validation report

The number of columns varies according to the checked application profiles of the Configuration page.  When a metadata record is valid, a green check is shown.  When it is invalid, a red cross is shown.  When the metadata record has not been validated, a question mark is shown.  For application profiles that do not apply to the metadata record, a N/A mark is shown.
