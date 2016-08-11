# Description

The Export from Google Analytics job entry, which is located under the File Transfer category in Spoon, allows you to export your Google Docs (Documents, Spreadsheets, Presentations, etc) from Google Drive to your local computer in various file formats (e.g. Microsoft Office 2007-compatible formats). It uses the [Google Drive 3.0 API](https://developers.google.com/drive/v3/reference/).

# Prerequisites

See [Google Analytics prerequisites](http://wiki.pentaho.com/display/EAI/Google+Analytics) for a detailed overview.  The Google Service Account must have permissions to the Google Drive APIs.  To export files, the files should be shared with the Google Service Account.

# Options

## Connection settings

Name | Description
---- | -----------
Service Account Email|The Google Service Account email address
Private key (p12) file|The local file path to the Private Key associated with the Service Account
Target Directory|The file path where the Google Drive documents should be exported to
Create target directory|Whether the job entry should create the target directory, if it does not exist
Add files to result|Whether the exported files should be added to the list of Result Files for processing in later job entries

## Export Settings

Name | Description
---- | -----------
Google Drive file format|The type of Google Docs file that should be exported (e.g. Document, Spreadsheet, Presentation, etc.)
Export file format|The desired file format of the exported file (e.g. DOCX, XLSX, PPTX, CSV, RTF, PDF, etc.)
Additional query options|Additional filter options that can be applied along with the file format ([API reference](https://developers.google.com/drive/v3/web/search-parameters)).  Use Debug logging level to see the final search parameters string.
Delete Google Drive copy?|Whether the Google Drive file should be deleted after export.  Note: This requires the Google Service Account to be the File Owner