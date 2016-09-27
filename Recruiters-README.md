In this project I demonstrate a wide range of software development skills that are/were put in use to build this web application:

##Research skills
The main problem this app solves is the automated generation of passport photos where the face of the individual is scaled and positioned as required by most standards. Most passport photo guidelines specify, among other requirements, what should be the distance between the chin and the top of the head (aka crown point) in the printed picture. For example, the Australian guidelines available [here](https://www.passports.gov.au/passportsexplained/theapplicationprocess/passportphotographguidelines/Pages/default.aspx) specifies that this distance should be bwtween 32mm and 36mm. However, the direct estimation of such facial landmarks (chin and crown point) can be challenging as they can be hidden by beards or hairstyles. Therefore, I have proposed an approach to estimate them based other arguably easier to detect such as eye pupils and lips extends. Using the annotations of [SCFace](http://www.scface.org/SCface%20-%20Surveillance%20Cameras%20Face%20Database.pdf) (a database of static images of human faces freely available for research purposes) I found that the chin and crown point can be estimated with an accuracy that is sufficient to automatically create passport photos that observe the scale and centering requirements. A more detailed report on the research is available here.

##Cross-platform C++
The core of this application is a **C++** library that detects facial landmarks on input images. For this aim, I have implemented a set of algorithms to detect the face location in the input image, and from there, the location of eye pupils and the lip's left and right corners. With these landmarks and some machine learning extracted from a validation training set, the crown and chin point of the face are detected and used to generate a passport photo ready to print. The implementation depends on library such as **OpenCV** and **Poco Libraries**. For unit testing and test runner **Google Test/Mock** is used.

## Building systems
**CMake** was chosen as the main build configuration system for this project because it offers a very desirable capability: You can write your source code from within _Visual Studio_ using the state-of-the-art code navigation/refactoring/intellisense tools such as Resharper C++ and Visual Assist _and_ still be able to build and run in Unix based operating systems _while_ maintaining a single build configuration system!
  
## Continuous integration
**Travis-CI** was selected as the continuous integration server given its ability to integrate well with GitHub and being free for opensource projects like this one.

 
 