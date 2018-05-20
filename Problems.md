### Installation problems

> CMake Error at /usr/share/cmake-3.5/Modules/FindPackageHandleStandardArgs.cmake:148 (message):   
>    Could NOT find Armadillo (missing: ARMADILLO_LIBRARY ARMADILLO_INCLUDE_DIR)

**Solution**   
Armadillo is not installed properly. Go to "Packages you neet to install" and do the Armadillo installation.



Rosserial
>Unable to sync with device; possible link problem or link software version mismatch such as hydro rosserial_python with >groovy Arduino

**Solution**
Don't use any Serial functionality in the Arduino sketch, not even "Serial.begin(9600);" 