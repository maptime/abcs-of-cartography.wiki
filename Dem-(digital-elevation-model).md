A way of representing the earth's height digitally. Also known as DTM (Digital Terrain Model).

Most common usage of DTM or DEM do not include man made structures in the height data. 

OSM does not include any DEM data.  

Lots of good government free data at lower resolution, such as ASTER from nasa, which is 30m resolution. Aster can have severe distortion in Downtown areas, where building height has affected remote sensing.  http://en.wikipedia.org/wiki/Advanced_Spaceborne_Thermal_Emission_and_Reflection_Radiometer

30m resolution is not very good for more hilly terrain, so not suitable for using to represent mountains, for example. Many municipalities in the US have much more detailed dems available. 

From Wikipedia: http://en.wikipedia.org/wiki/Digital_elevation_model

There is no common usage of the terms digital elevation model (DEM), digital terrain model (DTM) and digital surface model (DSM) in scientific literature. In most cases the term digital surface model represents the earth's surface and includes all objects on it. In contrast to a DSM, the digital terrain model represents the bare ground surface without any objects like plants and buildings (see the figure on the right).[1][2]


Surfaces represented by a Digital Surface Model include buildings and other objects. Digital Terrain Models represent the bare ground.
DTM is often used as a generic term for DSMs and DTMs, only representing height information without any further definition about the surface.[3] Other definitions equalise the terms DEM and DTM,[4] or define the DEM as a subset of the DTM, which also represents other morphological elements.[5] There are also definitions which equalise the terms DEM and DSM.[6] On the Web definitions can be found which define DEM as a regularly spaced GRID and a DTM as a three-dimensional model (TIN).[7] Most of the data providers (USGS, ERSDAC, CGIAR, Spot Image) use the term DEM as a generic term for DSMs and DTMs. All datasets which are captured with satellites, airplanes or other flying platforms are originally DSMs (like SRTM or the ASTER GDEM). It is possible to compute a DTM from high resolution DSM datasets with complex algorithms (Li et al., 2005). In the following the term DEM is used as a generic term for DSMs and DTMs.