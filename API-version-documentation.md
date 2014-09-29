The "API version" of the applet is returned when the applet is being selected. It is divided into a major version and a minor version. The size of each is one byte. If only the minor version mismatches, it is not necessary to update the OpenSC driver or applet version.

Changes in major versions indicate drastic changes - the applet or driver version needs to be updated.

### Changelog

| Version (Major.Minor) | Date          | Relevant changes |
| ------------- | ------------- | ------------- |
| 00.02         | 2014/09/29    | ECC key-gen: better debugging if failed |
| 00.01         | 2014/09/26    | Added API version feature |
| 00.00         | 2014/08/28    | Initial version |
