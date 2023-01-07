plays nicely with [cow.cpp](cow.md)

<details>
<summary>functions</summary>

```c
Vec cwiseAbs(Vec a);
Vec cwiseMin(Vec a);
Vec cwiseMax(Vec a);
Vec cwiseProduct(Vec a, Vec b);

```
</details>

<details open>
<summary>README</summary>

```
// { snail.h }                           .----.   @   @                         
//                                      / .-"-.`.  \v/                          
//                                      | | '\ \ \_/ )                          
//  a smol and slow linalg library    ,-\ `-.' /.'  /                           
//  ---------------------------------'---`----'----'            james-bern 2022 
//                                                                              
// WARNING_____________________________________________________________________ 
//                                                                              
// i expect strict-aliasing optimizations will break this                       
//                                                                              
// OVERVIEW____________________________________________________________________ 
//                                                                              
// vec2, vec3, and vec4 are   2-,   3-, and   4-vectors  respectively           
// mat2, mat3, and mat4 are 2x2-, 3x3-, and 4x4-matrices respectively           
//                                                                              
// "CONSTRUCTORS"______________________________________________________________ 
//                                                                              
// vectors and matrices are plain old data                                      
//                                                                              
// this code is valid C/C++                                                     
// vec3 v = { 1.0, 2.0, 3.0 };                                                  
// unforunately, this code is NOT                                               
// vec3 v = 2.0 * { 1.0, 2.0, 3.0 }; // will NOT compile                        
//                                                                              
// the typical "constructors" are                                               
// V2(real x, real y);                                                          
// V3(real x, real y, real z);                                                  
// V4(real x, real y, real z, real w);                                          
//                                                                              
// they enable code like this                                                   
// vec3 v = 2.0 * V3(1.0, 2.0, 3.0);                                            
//                                                                              
// reasonable rule of thumb: just use V2, V3, V4 every time you make a vector   
// (i.e. never use the curly brace plain old data "constructor" syntax)         
// vec3 v = V3(1.0, 2.0, 3.0);                                                  
// vec3 v = 2.0 * V3(1.0, 2.0, 3.0);                                            
//                                                                              
// there are also less commonly used constructors!                              
//                                                                              
// these are nice when porting from GLSL                                        
// V2(real x); // V2(x, x)                                                      
// V3(real x); // V3(x, x, x)                                                   
// V4(real x); // V4(x, x, x, x)                                                
//                                                                              
// these are nice is you're using V2 and friends everywhere                     
// M2(real xx, real xy, real yx, real yy);                                      
// M3(...);                                                                     
// M4(...);                                                                     
//                                                                              
// ACCESSORS___________________________________________________________________ 
//                                                                              
// the data of vector v can be accessed in multiple ways                        
// (but it is still the same plain old data)                                    
// -   v.x,  v.y,  v.y,  v.w                                                    
// -  v[0], v[1], v[2], v[3]                                                    
//                                                                              
// the data of TxT matrix M can be accessed with convenience function M(r, c)   
// - or, if you prefer, M.data[T * r + c]                                       
//                                                                              
// with cheat codes enabled (#define SNAIL_I_SOLEMNLY_SWEAR_I_AM_UP_TO_NO_GOOD) 
// you can also access vectors like this                                        
// -   v.r,  v.g,  v.b,  v.a                                                    
// -  v.xy                                                                      
// - v.xyz                                                                      
// - v.data[0], v.data[1], ...                                                  
//                                                                              
// FUNCTIONS___________________________________________________________________ 
//                                                                              
// inverse(M) returns the inverse of M, determinant(M) returns determinant...   
// e.g., solving a linear system A x = b                                        
//       mat3 A = M3(1.0, 1.0, -1.0, 2.0, 1.0, 3.0, 4.0, -1.0, 2.0);            
//       vec3 b = V3(5.0, 2.0, -1.0);                                           
//       vec3 x = inverse(A) * b;                                               
//       pprint(x);                                                             
//                                                                              
// ARITHMETIC OPERATOR OVERLOADING_____________________________________________ 
//                                                                              
// the typical arithmetic operators are overloaded                              
//                                                                              
// e.g., some random math                                                       
//       mat3 A = M3(1.0, 1.0, -1.0, 2.0, 1.0, 3.0, 4.0, -1.0, 2.0);            
//       vec3 b = V3(5.0, 2.0, -1.0);                                           
//       b += -(A * b) / 2;                                                     
//                                                                              
// NOTE! snail.cpp has no explicit notion of column vectors vs. row vectors     
//       the distinction is made only when necessary (and according to context) 
//                                                                              
// if M is a matrix and v is a vector then                                      
// - M * v --> $  M v$ (matrix times a column vector)                           
// - v * M --> $v^T M$ (row vector time a matrix)                               
//                                                                              
// NOTE! the * operator is NOT overloaded for vector-vector multpilication      
//       instead explicitly ask for the type of product you want                
// -          dot(a, b) --> $a^T b$ (inner product)                             
// -        outer(a, b) --> $a b^T$ (outer product)                             
// - cwiseProduct(a, b) -->         (cwise product)                             
```
</details>
