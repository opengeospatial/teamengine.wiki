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

-   :white_check_mark: :heavy_exclamation_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-core](https://github.com/opengeospatial/teamengine/tree/master/teamengine-core)] - GEH

Some files are missing source headers.

-   :white_check_mark: :heavy_exclamation_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-web](https://github.com/opengeospatial/teamengine/tree/master/teamengine-web)] - GEH

Some files are missing source headers.

-   :white_check_mark: :heavy_exclamation_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-console](https://github.com/opengeospatial/teamengine/tree/master/teamengine-console)] - GEH

Some files are missing source headers.

-   :white_check_mark: :heavy_exclamation_mark: [[https://github.com/opengeospatial/teamengine](https://github.com/opengeospatial/teamengine)] - GEH

Some files are missing source headers.

-   :white_check_mark: :heavy_check_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-tests](https://github.com/opengeospatial/teamengine/tree/master/teamengine-tests)] - GEH

-   :white_check_mark: :heavy_check_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-resources](https://github.com/opengeospatial/teamengine/tree/master/teamengine-resources)] - GEH

-   :white_check_mark: :heavy_exclamation_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-spi](https://github.com/opengeospatial/teamengine/tree/master/teamengine-spi)] - GEH

Some files are missing source headers.

-   :white_check_mark: :heavy_exclamation_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-virtualization](https://github.com/opengeospatial/teamengine/tree/master/teamengine-virtualization)] - GEH

Some files are missing source headers.

-   :white_check_mark: :heavy_exclamation_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-spi-ctl](https://github.com/opengeospatial/teamengine/tree/master/teamengine-spi-ctl)] - GEH

Some files are missing source headers.

-   :white_check_mark: :heavy_exclamation_mark: [[https://github.com/opengeospatial/teamengine/tree/master/teamengine-realm](https://github.com/opengeospatial/teamengine/tree/master/teamengine-realm)] - GEH

Some files are missing source headers.

Step 2: Manual Review
=============

We then carefully check java source file headers here, and explore git history to double check where files came from.

* The initial version of TEAM Engine was by Northrop Grumman.

* The source code was previously available under a Mozilla licence. See the [early commits](https://github.com/opengeospatial/teamengine/commits/master?after=345506b1dca3c1b407a7136ffb3cafd21ccb6dca+1014&branch=master).
