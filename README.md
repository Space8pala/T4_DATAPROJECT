# Data analysis project, Team 4 "Agriculture & Deforestation"
The dataset used for this analysis is the Land Use dataset by FAOSTAT
> The FAOSTAT Land Use domain contains data on twenty-one land use categories and twenty-three categories of irrigation and agricultural practices. Data are available yearly and by country, regional and global levels. The domain includes Land Use Indicators providing information on the percentage share of agricultural and forest land, and their sub-components, including irrigated areas and areas under organic agriculture, within a country land use matrix. Data are available at country, regional and global level, for the following elements: (in percentage) i) Share in Land area; ii) Share in Agricultural land, iii) Share in Cropland; and iv) Share in Forest land; (in ha/pc) v) Area per capita.

source: [FAOSTAT website](https://www.fao.org/faostat/en/?data#data/RL)

The main focus of this notebook will be the file `Inputs_LandUse_E_All_Data_NOFLAG.csv`, which contains the following columns:
- **Area Code**: integer id of the area where the entry is from; full list of areas: `Inputs_LandUse_E_AreaCodes.csv`;
- **Area Code (M49)**: M49 id of the area where the entry is from;
- **Area**: official name of the area;
- **Item Code**: integer id of the item; full list of possible items: `Inputs_LandUse_E_ItemCodes.csv`;
- **Item**: name of the item;
- **Element Code**: integer id if the element; full list or possible elements: `Inputs_LandUse_E_Elements.csv`;
- **Element**: name of the element;
- **Unit**: unit in which the observations are measured;
- **Y1961 - Y2025**: yearly observations of the given element of the given item in the given area;

The objective of this project is to use this detaset to examine the correlation between shrinking forest areas and growing agricultural areas over time in various countries.