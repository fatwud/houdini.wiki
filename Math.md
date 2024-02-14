# Matrix Manipulation
One of the core concepts of matrix manipulation is the identity matrix, generated in Houdini with the ident() function.
A 3x3 identify matrix would read as 


![](https://wikimedia.org/api/rest_v1/media/math/render/svg/41e7cbed13b2f1ebfd2280887ba113427c7378ff)


Effectively, you can think of it like this. By default, for a 3x3 the top row, (1,0,0) is x facing in the x direction.
For the middle row, (0,1,0) is y facing in the y direction.
And for the bottom row, (0,0,1) is z facing in the z direction.
Manipulating this will manipulate the way each vector faces.


Sin & Cosine functions
y = _A_cos(_Bx_ - _C_) + _D_
_A_ = Amplitude
_B_ = cycles from 0 to 2pi -> period = (2pi)/B
Therefore, _B_ values of 0 < _B_ < 1 will cause the period to be greater than 2pi, which will stretch the graph horizontally.
If _B_ is greater than 1, the period will be less than 2pi, shrinking the graph horizontally.
_C_ = horizontal shift (phase shift) when B = 1;
_D_ = vertical shift
