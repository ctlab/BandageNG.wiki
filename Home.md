# Intro

# Pre-built binaries
Pre-built Linux and Mac binaries are available from [Releases](https://github.com/ctlab/BandageNG/releases) page.

# Prerequisites (for building from the source code)
* Qt 6
* CMake
* C++17-compliant compiler

# Building from source
```shell
mkdir build
cd build
cmake ..
make
```
# New features:
## Rotate contig
To rotate contig you should hold down the right mouse button and move one of the ends of the contig.
![video_3](https://github.com/ctlab/BandageNG/assets/26687347/8251faa3-4ccf-47bd-beb9-b71e25b8ff77)

## Hi-C links visualization
You can visualize Hi-C links between different contigs in the de Bruijn graph. Hi-C links are shown like as dotted lines connecting the midpoints of contigs.

### Load Hi-C metadata
To load Hi-C metadata in Bandage you need to choose "Load Hi-C data" items in menu "File". You can load file with Hi-C data only after loading de Bruijn graph.

![image](https://github.com/ctlab/BandageNG/assets/26687347/c1764cd6-cf51-4873-81cb-0498ed9bdc21)

Below is an example of a Hi-C metadata TXT file:
```
v1	v2	hic_w
1268598	831795	6516
1072702	831795	5454
1268598	524477	1548
```
Hi-C metadata file should be in TXT format with three columns split by tab (/t). In the first and second columns there are IDs of contigs connecting by Hi-C links. In the third colums there is weight(number of Hi-C links). First row should contains name of columns.
### Draw graph with Hi-C links
To draw de Bruijn graph with Hi-C links you should click on the "Draw graph" button after lading Hi-C metadata.

![image](https://github.com/ctlab/BandageNG/assets/26687347/9bc0ee09-7031-4301-a0c1-df53728363d0)

### Filter Hi-C links
You should fit and choose filter settings and click on the "Draw graph" button to draw graph after change filter of Hi-C links visualization.

![image](https://github.com/ctlab/BandageNG/assets/26687347/073727c8-9b33-49e4-ae76-8ab2b029b4e0)

* You can choose min Hi-C weight, then Hi-C links with weight less then min weight will be not visualized.
* You can choose min length of contig's nucleic acid sequence. Hi-C link connecting short contigs wasn't shown.
* You can choose filter of Hi-C links inclusion:
    * **All edges** - All Hi-C links will be shown 

    ![image](https://github.com/ctlab/BandageNG/assets/26687347/771cbda1-fe54-4fd3-88e5-79510aceede8)

    * **All edges link groups** - All Hi-C links connecting contigs from different graph's connected components will be shown

    ![image](https://github.com/ctlab/BandageNG/assets/26687347/bb0be7e1-00d3-495e-90eb-1f1819461330)

    * **One edge links groups** - Only one Hi-C link between different graph's connected components will be shown
    
    ![image](https://github.com/ctlab/BandageNG/assets/26687347/a5fddbd0-cd75-47ad-9adf-7756cf3cbc9d)

### 



