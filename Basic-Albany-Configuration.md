Albany inherits most of its build information from Trilinos. To configure Albany with CMake, the only required option is to specify the path to an installed Trilinos.

		cmake \
		      -D ALBANY_TRILINOS_DIR:FILEPATH="/home/me/Trilinos/install-basic" \
		..

The Trilinos installation path should match the $TRILINSTALLDIR from the [[Trilinos build process|albany:-building-trilinos]].
