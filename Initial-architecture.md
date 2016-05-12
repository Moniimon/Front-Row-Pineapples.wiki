High-level technical architecture being followed, and, if
appropriate, any alternatives considered and why they weren’t
chosen. 
We will be using the SwinGame framework in context of C#
programming language.
We will use an Object Orientated Paradigm.
These option were chosen for efficiency, languages such as C++
would make the work slightly more difficult and the project would
not make full use of the benefits of the language. The familiarity of
the programming team with C# will also be able to help with the
development of this project.
Using the object oriented Para grim will allows us to create many
different images/objects with different properties such as
appearance, time on screen, extension or reduction of time, etc. and
allow us to use them in a common streamlined way. We will achieve
this by using an abstract class for the images without proper
implementation and then build child objects with different
implementation.
These images will be used by a unique class that controls the user
interface. This class will hold the different images in a ‘list’. We will
use a list because of the dynamic storage that it provides. 
