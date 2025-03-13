_**For v25.06**_

* **REMOVE** the features disabled in v24.06 (1 year before and older)
  * Attribubes
    * `SOFA_ATTRIBUTE_DISABLED.*\n.*".*".*"v24.06"` --> attributes (et plus vieux) remove (delta de 1 an)
    * `SOFA_ATTRIBUTE_DISABLED.*".*".*"v24.06"` (le meme sans saut de ligne)
  * Headers
    * `SOFA_HEADER_DISABLED.*".*".*"v24.06"` --> headers
    * `SOFA_HEADER_DISABLED.*\n.*".*".*"v24.06"`
  * Data
    * `RemovedData.*\n.*".*".*"v24.06"`       --> (et plus vieux) remove (delta de 1 an)
    * `RemovedData.*".*".*"v24.06"` (le meme sans saut de ligne)
* **SET to DISABLED** the deprecated features in previous versions
  * Attribubes
    * `SOFA_ATTRIBUTE_DEPRECATED.*\n.*".*".*"v25.06"` --> attributes
    * `SOFA_ATTRIBUTE_DEPRECATED.*".*".*"v25.06"` (le meme sans saut de ligne)
  * Headers
    * `SOFA_HEADER_DEPRECATED.*".*".*"v25.06"` --> headers
    * `SOFA_HEADER_DEPRECATED.*\n.*".*".*"v25.06"` --> (le meme sans saut de ligne)
  * Data
    * `DeprecatedData.*\n.*".*".*"v25.06"` --> passer en DISABLED
    * `DeprecatedData.*".*".*"v25.06"` (le meme sans saut de ligne)