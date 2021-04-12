To **configure** rollups with this tool your user needs a connection and permissions to the **Salesforce Metadata API**. The **Welcome** tab for the tool provides a check for this and help guide through the configuration required. If your org is using **My Domain** you will have a much easier time and no Remote Site setting will be required. Regardless though your user will need the following permissions.

- API Access
- Metadata API Access
- Modify All Data
- Author Apex
- Customize Application

**Known Issues**
- Starting with v2.13 of the too the Welcome page has been enhanced to improve the setup experience
- Session based IP restrictions can interfere with the tool, see [here](https://github.com/afawcett/declarative-lookup-rollup-summaries#usage-information-and-known-issues).