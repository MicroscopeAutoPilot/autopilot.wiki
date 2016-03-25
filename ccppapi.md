# AutoPilot C/C++ API

'''C++
    ////****************************************************************************
    //  Library initialization and termination:

    unsigned long begin(char* pJREFolderPath, char* AutoPilotJarPath);
    unsigned long end();

    ////****************************************************************************
    //  Error handling:

    void setLoggingOptions(bool pStdOut, bool pLogFile);

    void clearError();
    char* getLastJavaExceptionMessage();
    char* getLastError();

    ////****************************************************************************
    //  Other:

    void freePointer(void* pPointer);


    ////****************************************************************************
    //  Focus measures:

    double dcts16bit( short* pBuffer, 
                      int    pWidth, 
                      int    pHeight, 
                      double pPSFSupportDiameter);

    double tenengrad16bit( short* pBuffer, 
                           int    pWidth, 
                           int    pHeight, 
                           double pPSFSupportDiameter);

    double isores16bit(	short* pBuffer, 
                        int    pWidth, 
                        int    pHeight, 
                        double pPSFSupportDiameter);

    ////****************************************************************************
    //  smart argmax function:

    int	argmax(	int pNumberOfPoints,
                double* pX,
                double* pY,
                double* pFittedY,
                double* pResult);

    ////****************************************************************************
    //  Stack analysis:

    int	   setParameter( char*  pString,
                         double pValue);

    int	   newStack( double* pZArray,
                     int     pZArrayLength);

    double loadPlane( short* pBuffer, 
                      int    pWidth, 
                      int    pHeight);

    double getResult( double  pMaxWaitTimeInSeconds,
                      char*   pString,
                      double* pResultArray,
                      int     pResultArrayLength);


    ////****************************************************************************
    //  Microscope state solvers:

    int l2solveSSP( bool    pAnchorDetection,
                    bool    pSymmetricAnchor,
                    int     pNumberOfWavelengths,
                    int     pNumberOfPlanes,
                    int     pSyncPlaneIndex,
                    double* pCurrentStateVector,
                    double* pObservationsVector,
                    bool*   pMissingObservations,
                    double* pNewStateVector);
																		
    int	l2solve( bool    pAnchorDetection,
                 bool    pSymmetricAnchor,
                 int     pNumberOfWavelengths,
                 int     pNumberOfPlanes,
                 bool*   pSyncPlaneIndices,
                 double* pCurrentStateVector,
                 double* pObservationsVector,
                 bool*   pMissingObservations,
                 double* pNewStateVector);

    int	qpsolve( bool    pAnchorDetection,
                 bool    pSymmetricAnchor,
                 int     pNumberOfWavelengths,
                 int     pNumberOfPlanes,
                 bool*   pSyncPlaneIndices,
                 double* pCurrentStateVector,
                 double* pObservationsVector,
                 bool*   pMissingObservations,
                 double* pMaxCorrections,
                 double* pNewStateVector);

    int extrasolve( int     pNumberOfWavelengths,
                    int     pNumberOfPlanes,
                    int     pNumberOfDOFs,
                    double* pCurrentStateVector,
                    double* pObservationsVector,
                    bool*   pMissingObservations,
                    double* pMaxCorrections,
                    double* pNewStateVector);
'''

