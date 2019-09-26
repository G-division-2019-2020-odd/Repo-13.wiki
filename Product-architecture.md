## Clustering of associated functions and sub-functions into module chunks.
![fkhakj](https://github.com/G-division-2019-2020-odd/Repo-13/blob/master/Screenshot%20(43).png)
## component hierarchy 
![kjdhfla](https://github.com/G-division-2019-2020-odd/Repo-13/blob/master/Screenshot%20(44).png)
## Interaction deatils of subsystems
| | |holding unit|indication unit|detection unit|
|-|-|------------|---------------|--------------|
|Carving unit|Energy|yes|yes|yes|
||Data|no|no|yes|
||Material|yes|no|yes|
||Spatial|yes|no|no|

* When the switch is turned on the power supply is connected to the carving unit , further which supplies energy to other subsystems.
* carving unit sends signals to the detection unit.
* carving on wax is possible by interaction material between carving unit and holding unit.
* carving unit and holding unit both share the spatial arrangement for carving.

| | |carving unit|indication unit|detection unit|
|-|-|------------|---------------|--------------|
|holding unit|Energy|no|no|no|
||Data|no|no|yes|
||Material|yes|no|no|
||Spatial|yes|no|no|*

* holding unit sends signals to the detection unit.

| | |holding unit|carving unit|detection unit|
|-|-|------------|---------------|--------------|
|indication unit|Energy|no|no|no|
||Data|no|no|yes|
||Material|no|no|no|
||Spatial|no|no|no|

* data is shared between indication and detection unit.

| | |holding unit|indication unit|carving unit|
|-|-|------------|---------------|--------------|
|detection unit|Energy|no|no|no|
||Data|yes|yes|yes|
||Material|no|no|no|
||Spatial|no|no|no|

* detection unit sends signals for proper working for subsystems.