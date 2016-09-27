In this project I demonstrate a wide range of software development skills that are/were put in use to build this web application:

##Research skills
The main problem this app solves is the automated generation of passport photos where the face of the individual is scaled and positioned correctly as required by most standards. Most passport photo guidelines specify, among other requirements what should be the distance between the chin and the top of the head (aka crown point) in the printed picture. For example, the Australian guidelines available [here](https://www.passports.gov.au/passportsexplained/theapplicationprocess/passportphotographguidelines/Pages/default.aspx) specifies that this distance should be 34mm +/- 2mm.

##Cross-platform C++
The core of this application is a C++ library that detects facial landmarks on input images. For this I have implemented a set of algorithms to detect the biggest face in the input image, the location of eye centers and the lip's left and right corners. With this information and using training data from a validation set requested at , tThis is done with the help of OpenCV library
 
 