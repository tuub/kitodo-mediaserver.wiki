The Mediaserver provides two configuration files - *default.yml* and *local.yml*. *default.yml* provides default values and should not be modified. In the *local.yml* you can set your configuration.

The configuration file is in [YAML](https://en.wikipedia.org/wiki/YAML) format. 

## Database configuration

You have to use the Spring settings to tell Mediaserver your database settings.

### MySQL

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost/mediaserver?autoReconnect=true&useSSL=false
    username: kitodo
    password: kitodo
```

The `url` parameter uses the format `jdbc:mysql://DB-HOSTNAME/DB-NAME?autoReconnect=true&useSSL=false`

## Configuration parameters

* **`logging`**:
  * `path` (string: filesystem path): Path to the directory where log files should be saved.
  
* **`fileserver`**:
  * `filePathPattern` (string: URL path): The URL path to use for the file server. `/files/{workId}/**` will work for an URL like *http://<span>d</span>omain.de/files/ABC123/...*.
  * `caching` (bool): `true` or `false` - Enable or disable caching of produced derivatives. 
  * `cachePath` (string: filesystem path): Path to the cache files. The folder needs write permissions from the fileserver process.
  * `masterFileReaderXsl` (string: filesystem path): Path to a XSL file for reading work meta data.
  * `cacheClearCron` (string: UNIX Cron format): If scheduling is used this is the schedule in [UNIX cron](https://en.wikipedia.org/wiki/Cron) format like `0 5 2 * * *`.
  * `cacheClearSince` (int: seconds): File that are touched since this value should be deleted by a cache clear run.

* **`conversion`**:
  * `jpeg`:
    * `defaultSize` (int): The default size in pixels the images are resized to.
  * `useGraphicsMagick` (bool): `true` or `false` - Weather to use [GraphicsMagick](http://www.graphicsmagick.org/) for image conversion.
  * `pathExtractionPatterns` (list of regex strings): TODO
  * `watermarker`:
    * `enabled` (bool): TODO
    * `minSize` (int: pixels): TODO
    * `renderMode` (string): TODO 
    * `textMode`: TODO
      * `content` (string): TODO
      * `font` (string): TODO
      * `colorRGB` (string: RGB): TODO
      * `size` (int: points): TODO 
      * `gravity` (string): TODO
      * `offsetX` (int: pixels): TODO
      * `offsetY` (int: pixels): TODO
    * `imageMode`:
      * `path` (string): TODO
      * `opacity` (int: percent): TODO
      * `gravity` (string): TODO
      * `offsetX` (int: pixels): TODO
      * `offsetY` (int: pixels): TODO
    * `extendCanvas`:
      * `enabled` (boolean): TODO
      * `backgroundColorRGB` (string: RGB): TODO
      * `addX` (int: pixels): TODO
      * `addY` (int:pixels): TODO

* **`mets`**:
  * `originalFileGrpSuffix` (string): `ORIGINAL`, `PRESENTATION` or `FULLTEXT` - Which file group from the METS file should be used.

* **`importer`**:
  * `hotfolderPath` (string: filesystem path): The directory where the mediaserver should check for new works to import.
  * `importingFolderPath` (string: filesystem path): /usr/local/kitodo/mediaserver/importing/
  * `tempWorkFolderPath` (string: filesystem path): /usr/local/kitodo/mediaserver/import_temp/
  * `errorFolderPath` (string: filesystem path): If there are errors importing a work they get moved to this folder.
  * `workFilesPath` (string: filesystem path): All successfully imported works are in the directory. This is the main storage of the original work files and images where the Mediaserver looks for to create derivatives.
  * `workIdRegex` (string: regex): The work IDs must match this regular expression pattern to be valid.
  * `cron` (string): For job scheduling this defines when the jobs will run. It uses [UNIX cron](https://en.wikipedia.org/wiki/Cron) format like `0 5 2 * * *`.
  * `validationFileGrps` (list of strings): Valid entries: `ORIGINAL`, `PRESENTATION` and `FULLTEXT` TODO

* **`ui`**: Settings for UI - the web interface
  * `pagination`:
    * `elementsPerPage`:
      * `availableValues` (list of int): Number of elements that are available in the dropdown field under lists
  * `works`:
    * `searchableFields` (list of string): Which data base fields are searchable by "field:pattern" in the UI's search field
