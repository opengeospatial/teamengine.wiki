TEAM Engine Provenance Review
===========================

TEAM Engine code providence review, covering issues raised for each module
in TEAM Engine. The goal here is to check the headers (fill them in if
needed) and confirm that the information is correct. We can also list
GitHub issues against any inconsistencies discovered.

Acknowledgement: This review is based on the template provided by the [GeoServer Provenance Review](https://github.com/geoserver/geoserver/wiki/GeoServer-Provenance-Review).

|**Key**           | Definition |
|--------------------|------------|
| :grey_question:    | not checked yet |
| :question:         |check in progress |
| :question: :heavy_exclamation_mark: | check is stuck, header or license requires developer attention |
| :white_check_mark: :heavy_check_mark: | checked, all clear |
| :white_check_mark: :heavy_exclamation_mark: | checked, warning (missing information) |
| :white_check_mark: :bangbang: | checked, fix me! requires developer attention |


There are two main steps to this review. The first step is to run an automated review. The second step is to carefully and manually review the files that have been flagged up by the automated review. We also use the second step to verify that the automated review worked correctly.


Step 1: Automated Review
=========

**Modules**

-   :white_check_mark: :heavy_exclamation_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-core](https://github.com/opengeospatial/teamengine/tree/master/teamengine-core)]

Some files are missing source headers.

-   :white_check_mark: :heavy_check_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-web](https://github.com/opengeospatial/teamengine/tree/master/teamengine-web)]

-   :white_check_mark: :heavy_check_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-console](https://github.com/opengeospatial/teamengine/tree/master/teamengine-console)]

-   :white_check_mark: :heavy_check_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-tests](https://github.com/opengeospatial/teamengine/tree/master/teamengine-tests)]

-   :white_check_mark: :heavy_check_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-resources](https://github.com/opengeospatial/teamengine/tree/master/teamengine-resources)]

-   :white_check_mark: :heavy_check_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-spi](https://github.com/opengeospatial/teamengine/tree/master/teamengine-spi)]


-   :white_check_mark: :heavy_check_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-virtualization](https://github.com/opengeospatial/teamengine/tree/master/teamengine-virtualization)]

-   :white_check_mark: :heavy_check_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-spi-ctl](https://github.com/opengeospatial/teamengine/tree/master/teamengine-spi-ctl)]


-   :white_check_mark: :heavy_check_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-realm](https://github.com/opengeospatial/teamengine/tree/master/teamengine-realm)]



Step 2: Manual Review
=============

We then carefully check java source file headers here, and explore git history to double check where files came from.

* Multiple organisations have contributed code to the project.

* The source code was previously available under a Mozilla licence. See the [early commits](https://github.com/opengeospatial/teamengine/commits/master?after=345506b1dca3c1b407a7136ffb3cafd21ccb6dca+1014&branch=master).

* The source code is now published under an [Apache 2.0 licence](https://github.com/opengeospatial/teamengine/blob/master/LICENSE.txt).

Created list of copyright holders by using [this](https://github.com/search?q=repo%3Aopengeospatial%2Fteamengine%20copyright&type=code) search query.

The list was created manually:

* Alex Gorbatchev
* Asir S Vedamuthu of WebMethods Inc.
* Fabrizio Vitale jointly with the Institute of Methodologies for Environmental Analysis (IMAA) part of the Italian National Research Council (CNR)
* Intecs SPA
* Northrop Grumman Corporation
* OGC
* W3C (MIT, INRIA, Keio)

Tools
=============

The following python script was used to help detect source files that were missing headers.

```python

import glob,os

# This script is used to help generate a Provenance Review

modules = []


def findMavenLibraries(d):

    for path in os.listdir(d):
        full_path = os.path.join(d, path)
        if os.path.isfile(full_path):
            if 'pom.xml' in full_path:
                modules.append(full_path)

        else:
            findMavenLibraries(full_path)



def findSourceHeader(d):

    for path in os.listdir(d):
        full_path = os.path.join(d, path)
        if os.path.isfile(full_path):
            if full_path.endswith('.java'):           
                with open(full_path, 'r') as file:
                    data = file.read().replace('\n', '')
                    trimmeddata = data.strip()
                    if trimmeddata.startswith('package'):
                        print ('No source header found in '+full_path)
                        

        else:
            findSourceHeader(full_path)

findMavenLibraries('/Users/ogc/Documents/GitHub/teamengine')
outfile = open('output3.txt','w')
for module in modules:    
    modulepath = module.replace('/pom.xml','').replace('/Users/ogc/Documents/GitHub/teamengine/','https://github.com/opengeospatial/teamengine/tree/master/')
    modulepath = modulepath.replace('/pom.xml','').replace('/Users/ogc/Documents/GitHub/teamengine','https://github.com/opengeospatial/teamengine')
    print ('== Module '+modulepath)
    outfile.write('-   :grey_question: [['+modulepath+']('+modulepath+')] \n \n')
    print ('\n')    
    findSourceHeader(module.replace('/pom.xml',''))
    print ('\n')
outfile.close()




```