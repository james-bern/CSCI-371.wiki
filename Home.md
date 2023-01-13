# todo

[💡](#-itri)
[🐇](#-mesh)

[🐌](#-snailcpp)

# 🐄 cow.cpp

## 🙋‍♀️ FAQ's

* to return to the top of the docs, press the `Home` key on your keyboard
* ignore anything prefixed with an underscore (i.e., call `soup_draw(...)`, not `_soup_draw(...)`)
* for help while cow is running, especially if you forget the hotkeys, just press `?` on the keyboard (don't forget to hold shift)
* `real` is a typedef for `double`
* `vecX` usually means "this can be either a `vec2` or a `vec3`"
* `void foo(real x, real y, real z = 0.0);` means "you can call this function without specifying `z` and the default argument of `0.0` will be filled in for you"; i.e., `foo(2.0, 1.0)` is equivalent to `foo(2.0, 1.0, 0.0);`
* unless otherwise specified, angles are in radians
* coordinate systems are always right-handed
* the world y-axis points up
* good luck; have fun; make moovies -jim

## 👋 hello
* here is an (empty) cow app
```c
void app() {
    // ...
    while (cow_begin_frame()) {
        // ...
    }
}
```
* and here is the same app with some comments
```c
void app() {
    // hi!--i'm an "app"
    // code *here* (before the loop) runs only once; good place to...
    // - set up a camera
    // - allocate memory
    // - precompute anything that won't change during the app
    while (cow_begin_frame()) {
        // hello!--this is the app's "loop", which runs over and over until the user quits
        // code *here* (inside the loop) is run once per frame; good place to...
        // - update whatever stuff you stored in memory before
        // - draw stuff!
        // - interact with stuff!
        // - immediate mode graphical user interface!
    }
}
```
* a small app might look something like this (don't panic; experiment!)
```c
void app() {
    Camera2D camera = { 5.0 };
    vec2 foo[] = { { -1.0, -1.0 }, { -1.0, 1.0 }, { 1.0, 1.0 }, { 1.0, -1.0 } };
    bool bar = false;
    while (cow_begin_frame()) {
        camera_move(&camera);
        mat4 PV = camera_get_PV(&camera);
        gui_checkbox("bar", &bar);
        widget_drag(PV, 4, foo);
        soup_draw(PV, SOUP_QUADS, 4, foo, NULL, (!bar) ? monokai.red : monokai.blue);
    }
}
```
* to run a couple apps sequentially, we can do this...
```c
// void app_A() {
//     while (cow_begin_frame()) {
//         printf("A\n");
//     }
// }
// 
// void app_B() {
//     while (cow_begin_frame()) {
//         printf("B\n");
//     }
// }
// 
// int main() {
//     _cow_init();
//     _cow_reset();
//     app_A();
//     _cow_reset();
//     app_B();
// }
```
* ...though you will probably prefer the ✨APP api✨, which uses macro magic to give us menu controls (press ? while running to explore)
  * `APPS { ... }` is a main menu block
  * `APP(name);` is an app, which should be a function `void name() { ... }` with a `while (cow_begin_frame()) { ... }` loop inside it
```c
void app_A() {
    while (cow_begin_frame()) {
        printf("A\n");
    }
}

void app_B() {
    while (cow_begin_frame()) {
        printf("B\n");
    }
}

int main() {
    APPS {
        APP(app_A);
        APP(app_B);
    }
}
```

_**note:** the syntax must be followed carefully; don't mix and match with `_cow_init();`, `_cow_reset();`; don't write `app_A()` instead of `APP(app_A);`_

## 📐 defines
**some useful macros** (written here as if they were functions)
```c
void ASSERT(bool condition);
```
* `ASSERT(condition);` crashes the program is `condition` is false
```c
PI
HUGE_VAL
TINY_VAL
```
* `PI` is $\pi$
* `HUGE_VAL` is big real number
* `TINY_VAL` is a tiny real number
```c
real RAD(real degrees);
real DEG(real radians);
```
* `RAD(theta)` converts from degrees -> radians; returns $\frac{\pi}{180.0}*\theta$
* `DEG(theta)` converts from radians -> degrees; returns $\frac{180.0}{\pi}*\theta$
```c
real ABS(real a);
real SGN(real a);
real MIN(real a, real b);
real MAX(real a, real b);
real AVG(real a, real b);
```
* `ABS(a)` return $|a|$
* `SGN(a)` returns $\text{sgn}(a)$
* `MIN(a, b)` returns $\min(a,b)$
* `MAX(a, b)` returns $\max(a,b)$
* `AVG(a, b)` return $(a + b)/2$
```c
bool IS_ZERO(real a);
bool ARE_EQUAL(real a, real b);
bool IS_BETWEEN(real p, real a, real b);
```
* `IS_ZERO(a)` returns whether `a` is approximately zero
* `ARE_EQUAL(a, b)` returns whether `a` and `b` are approximately equal
* `IS_BETWEEN(p, a, b)` returns whether `p` is approximately in the interval $[a, b]$
```c
real LERP(real t, real a, real b);
vecX LERP(real t, vecX a, vecX b);
real INVERSE_LERP(real p, real a, real b);
real LINEAR_REMAP(real p, real a, real b, real c, real d);
real CLAMP(real p, real a, real b);
```
* `LERP(t, a, b)` returns $\mathbf{p} = (1-t)\*\mathbf{a} + t\*\mathbf{b}$ i.e. "linearly interpolates" aka "lerps" between `a` and `b`
* `INVERSE_LERP(p, a, b)` returns $t = \frac{p - a}{b - a}$
* `LINEAR_REMAP(p, a, b, c, d)` returns `LERP(INVERSE_LERP(p, a, b), c, d)`
* `CLAMP(p, a, b)` returns $\min\left(\max(p,a),b\right),$ i.e. "clamps" $p$ to the interval $[a, b]$
```c
// convert from Fahrenheit -> Celsius
real celsius = LINEAR_REMAP(fahrenheit, 32.0, 212.0, 0.0, 100.0);
```
```c
// enforce "theta must be between -90 deg and +90 deg"
theta = CLAMP(theta, -RAD(90), RAD(90));
```

<hr>

```c
int _COUNT_OF(T fixed_size_array[]);
````
* `_COUNT_OF(foo)` returns the number of elements in fixed size array `foo`; use at your own risk

## 🎲 random
```c
real random_real(real lower_bound, real upper_bound);
real random_sign();
```
* `random_real(lower_bound, upper_bound)` returns a random real in the `lower_bound` to `upper_bound` range
* `random_sign()` returns either `1.0` and `-1.0` with equal probability

## 💪 sbuff
**simple `std::vector` alternative**

```c
template <typename T> struct StretchyBuffer {
    int length;
    int _capacity;
    T *data;
    T &operator [](int index) { return data[index]; }
};
template <typename T> void sbuff_push_back(StretchyBuffer<T> *buffer, T element);
template <typename T> void sbuff_free(StretchyBuffer<T> *buffer);
```
* `int length` is the number of elements currently stored in the stretchy buffer
* `sbuff_push_back(&buffer, element);` appends (a copy of) `element` to `buffer`'s internal `data` array
* `sbuff_free(&buffer);` frees `buffer`'s internal `data array` and zeroes out the struct
```c
// print "42" in an incredibly roundabout fashion
StretchyBuffer<int> numbers = {};
sbuff_push_back(&numbers, 4);
sbuff_push_back(&numbers, 2);
ASSERT(numbers.length == 2);
printf("%d%d\n", numbers[0], numbers[1]);
sbuff_free(&numbers);
```

## 🌎 globals
**all of cow.cpp's "state" that you might need to access directly is bundled up in this single struct**

_**note:** this data is understood to be read-only_
```c
struct Globals {
    mat4 NDC_from_Screen;
    mat4 Identity; // NDC_from_NDC
```
* `globals.NDC_from_Screen` is the transform that maps from screen coordinates (i.e. pixel coordinates; good for writing GUI) to normalized device coordinates aka NDC (what OpenGL needs to draw something)
* `globals.Identity` is the 4x4 identity matrix 🤷‍♂️; it is also the matrix that takes us from NDC to NDC
```c
    bool key_pressed[];
    bool key_held[];
    bool key_released[];
    bool shift_held;
```
* `globals.key_pressed[key]` is whether that key was just pressed; key can be `'a'`, `'b'`, ..., `'0'`, `'1'`, ..., `COW_KEY_SPACE`, `COW_KEY_TAB`, `COW_KEY_ARROW_LEFT`, `COW_KEY_ARROW_RIGHT`, `COW_KEY_ESCAPE`
* `globals.key_held[key]` is whether that key is currently being held
* `globals.key_released[key]` is whether that key was just released
* `globals.shift_held` is whether shift is currently held
```c
    bool mouse_left_pressed;
    bool mouse_left_held;
    bool mouse_left_released;
    bool mouse_right_pressed;
    bool mouse_right_held;
    bool mouse_right_released;
    real mouse_wheel_offset;
    vec2 mouse_position_Screen;
    vec2 mouse_position_NDC;
    vec2 mouse_change_in_position_Screen;
    vec2 mouse_change_in_position_NDC;
    int _mouse_owner;
};
Globals globals;
```
* `globals.mouse_left_pressed` is whether the left mouse button was just pressed
* `globals.mouse_wheel_offset` is how far (in some random units) the mouse wheel was scrolled since last frame; this is a signed quantity
* `globals.mouse_position_Screen` is the position of the mouse in screen coordinates
* `globals.mouse_position_NDC` is the position of the mouse in normalized device coordinates
* `globals.mouse_change_in_position_Screen` is the change in the mouse's position since last frame in screen coordinates
* `globals.mouse_change_in_position_NDC` is the change in the mouse's position since last frame in normalized device coordinates
* `globals._mouse_owner` is used internally, and says which part of cow.cpp currently "owns" the mouse input; it can be `COW_MOUSE_OWNER_NONE`, `COW_MOUSE_OWNER_GUI`, `COW_MOUSE_OWNER_WIDGET`

## 🐭 mouse
**get the mouse position (and change in position) in world coordinates**
```c
vec2 mouse_get_position(mat4 PV);
vec2 mouse_get_change_in_position(mat4 PV);
```
* `mouse_get_position(PV)` returns the mouse's position in world coordinates, given matrix $\mathbf{PV}$ (e.g., from a Camera2D)
* `mouse_get_position(PV)` returns the mouse's change in position since last frame in world coordinates, given matrix $\mathbf{PV}$
```c
vec2 s_mouse = mouse_get_position(PV);
soup_draw(PV, SOUP_POINTS, 1, &s_mouse, NULL, monokai.red);
```
## 🎨 color
`monokai` is the codebase's unofficial color palette:
```c
monokai.red
monokai.orange
monokai.yellow
monokai.green
monokai.blue
monokai.purple
monokai.brown
monokai.white
monokai.gray
monokai.black
```
we also have a few useful functions that return colors:
```c
vec3 color_kelly(int i);
vec3 color_plasma(real t);
vec3 color_rainbow_swirl(real t);
```
* `color_kelly(i)` returns the `i`-th (not counting black or white) kelly color; there are 20 kelly colors: yellow, purple, ...; `i` is wrapped around if outside the range
* `color_plasma(real t)` returns a color from the plasma colormap; `t` is clamped if outside the range $[0, 1]$
* `color_rainbow_swirl(real t)` returns a color from a silly cyclic rainbow colormap

## 🎥 camera
**a simple 2D camera and 3D perspective/orthographic orbit camera**

```c
struct Camera2D {
    real screen_height_World;
    real o_x;
    real o_y;
};
```
* `real screen_height_World` is the height of the screen in world coordinates
* `real o_x` is the x-coordinate of the camera's position
* `real o_y` is the y-coordinate of the camera's position

```c
struct Camera3D {
    union {
        real persp_distance_to_origin;
        real ortho_screen_height_World;
    };
    real angle_of_view;
    real theta;
    real phi;
    real o_x;
    real o_y;
```
_**note:** to use an ortho camera, set `angle_of_view` to 0_
* `real persp_distance_to_origin` is the distance from a perspective camera's (world) position to the world origin
* `real ortho_screen_height_World` is the height of the screen in world coordinates for an ortho camera
* `real angle_of_view` is the angle of view for a perspective camera; set to 0 to use an ortho camera
* `real theta` is the camera's yaw
* `real phi` is the camera's pitch
* `real o_x` is analogous to the same field in a `Camera2D` (though hard to summarize in words)
* `real o_y` is analogous to the same field in a `Camera2D` (though hard to summarize in words)

```c
void camera_move(CameraXD *camera);
void camera_attach_to_gui(CameraXD *camera);
mat4 camera_get_C(CameraXD *camera);
mat4 camera_get_V(CameraXD *camera);
mat4 camera_get_P(CameraXD *camera);
mat4 camera_get_PV(CameraXD *camera);
```
_**note:** `CameraXD` means the function can be called on a `Camera2D` or a `Camera3D`_
* `camera_move(camera);` lets you move the camera using mouse controls; rotate by holding left mouse button, pan by holding right mouse button, zoom with the mouse wheel
* `camera_attach_to_gui(camera);` reads out the camera to the gui with sliders

* `camera_get_C(camera)` returns the camera matrix
```math
\mathbf{C}=\begin{bmatrix}\mathbf{x}&\mathbf{y}&\mathbf{z}&\mathbf{o}\\0&0&0&1\end{bmatrix}
```
* `camera_get_V(camera)` returns the view matrix $\mathbf{V}=\mathbf{C}^{-1}$
* `camera_get_P(camera)` returns the projection matrix $\mathbf{P}$
* `camera_get_PV(camera)` returns $\mathbf{P}\mathbf{V}$


```c
Camera2D camera = { 10.0 };
while (cow_begin_frame()) {
    camera_move(&camera);
    mat4 PV = camera_get_PV(&camera);
    // ...
}
```

```c
Camera3D camera = { 10.0, RAD(45) };
while (cow_begin_frame()) {
    camera_move(&camera);
    mat4 PV = camera_get_PV(&camera);
    // ...
}
```

## 🍲 soup
**triangle-soup, "point-soup" (point cloud), line...soup?** the possibilities are truly endless

```c
void soup_draw(
    mat4 PVM,
    int primitive,
    int num_vertices,
    vecX *vertex_positions, // X is 2 (XY) or 3 (XYZ)
    vecY *vertex_colors,    // Y is 3 (RGB) or 4 (RGBA)
    vecY color_if_vertex_colors_is_NULL,
    real size_in_pixels = 0,
    bool use_world_units_instead_of_pixels = false, 
    bool force_draw_on_top = false);
```
* `mat4 PVM` is the transform matrix
* `int primitive` can be `SOUP_POINTS`, `SOUP_LINES`, `SOUP_LINE_STRIP`, `SOUP_LINE_LOOP`, `SOUP_TRIANGLES`, `SOUP_TRIANGLE_FAN`, `SOUP_TRIANGLE_STRIP`, `SOUP_TRIANGLE_MESH` `SOUP_QUADS`, `SOUP_QUAD_MESH`
* `int num_vertices` is the number of vertices supplied
* `vecX *vertex_positions` are the positions of those vertices
* `vecY *vertex_colors` are the colors of those vertices; pass NULL to draw all vertices the same color
* `vecY color_if_vertex_colors_is_NULL` is the color used for drawing if `vertex_colors` is NULL
* `real size_in_pixels` is the size of the primitive in pixels; ignored when drawing triangles and quads; pass 0 to use default size
* `bool use_world_units_instead_of_pixels` changes the interpretation of `size_in_pixels` to be world units
* `bool force_draw_on_top` is whether you want to force the primitives to be drawn on top of everything else


```c
int num_vertices = 4;
vec2 *foo = (vec2 *) calloc(num_vertices, sizeof(vec2));
int k = 0;
foo[k++] = { -1.0, -1.0 };
foo[k++] = { -1.0,  1.0 };
foo[k++] = {  1.0,  1.0 };
foo[k++] = {  1.0, -1.0 };
soup_draw(PV, SOUP_QUADS, num_vertices, foo, NULL, monokai.red);
```

```c
vec2 foo[] = { { -1.0, -1.0 }, { -1.0, 1.0 }, { 1.0, 1.0 }, { 1.0, -1.0 } };
soup_draw(PV, SOUP_QUADS, _COUNT_OF(foo), foo, NULL, monokai.red);
```

```c
StretchyBuffer<vec2> vertex_positions = {};
sbuff_push_back(&vertex_positions, { -1.0, -1.0 });
sbuff_push_back(&vertex_positions, { -1.0,  1.0 });
sbuff_push_back(&vertex_positions, {  1.0,  1.0 });
sbuff_push_back(&vertex_positions, {  1.0, -1.0 });
soup_draw(PV, SOUP_POINTS, vertex_positions.length, vertex_positions.data, NULL, monokai.red);
```

## 🥫 eso
**"easy soup"**; it's a wrapper around `soup_draw(...)` that handles memory for you

* "eso" rhymes with "miso" :)
```c
void eso_begin(mat4 PVM, int primitive, real size_in_pixels = 0, bool use_world_units_instead_of_pixels = false, bool force_draw_on_top = false);
void eso_color(real r, real g, real b, real a = 1.0);
void eso_color(vec3 rgb, real a = 1.0);
void eso_vertex(real x, real y, real z = 0.0);
void eso_vertex(vec2 xy);
void eso_vertex(vec3 xyz);
void eso_end();
```
_**note:** `eso_color(...)` and `eso_vertex(...)` have a multiple (equivalent) signatures; call whichever version is most convenient for your data_
* call `eso_begin(...);` to start a drawing
* call `eso_color(...);` to set the color used by subsequent calls to `eso_vertex(...)`
* call `eso_vertex(...);` to draw a vertex
* call `eso_end(...);` to finish the drawing

```c
// draw a box (2D)
eso_begin(PV, SOUP_QUADS);
eso_color(1.0, 0.0, 0.0);
eso_vertex(-1.0, -1.0);
eso_vertex(-1.0,  1.0);
eso_vertex( 1.0,  1.0);
eso_vertex( 1.0, -1.0);
eso_end();
```
```c
// draw some axes :)
vec3 o = { 0.0, 0.0, 0.0 };
vec3 x = { 0.1, 0.0, 0.0 };
vec3 y = { 0.0, 0.1, 0.0 };
vec3 z = { 0.0, 0.0, 0.1 };
eso_begin(PV, SOUP_LINES);
eso_color(monokai.red);
eso_vertex(o);
eso_vertex(o + x);
eso_color(monokai.green);
eso_vertex(o);
eso_vertex(o + y);
eso_color(monokai.blue);
eso_vertex(o);
eso_vertex(o + z);
eso_end();
```

## 🧐 gui
**immediate mode gui**; thanks Casey Muratori!

```c
void gui_printf(const char *format, ...);
void gui_readout(char *name, int *variable);
void gui_readout(char *name, real *variable);
bool gui_button(char *name, int hotkey = '\0');
void gui_checkbox(char *name, bool *variable, int hotkey = '\0');
void gui_slider(
        char *name,
        int *variable,
        int lower_bound,
        int upper_bound,
        int decrement_hotkey = '\0',
        int increment_hotkey = '\0',
        bool loop = false);
void gui_slider(
        char *name,
        real *variable,
        real lower_bound,
        real upper_bound,
        bool readout_in_degrees = false);
```
* `gui_printf(...);` follows the syntax of `printf(...)` but prints a line to the gui instead of to the terminal
* `gui_readout(name, variable);` prints a variable to the gui so you can inspect it
* `gui_button(name, hotkey)` returns true iff you just pressed the corresponding button or hotkey
* `gui_checkbox(name, variable, hotkey);` lets you toggle the boolean `variable` true / false
* `gui_slider(name, variable, lower_bound, upper_bound, decrement_hotkey, increment_hotkey, loop);` lets you scrub the integer `variable` in the inclusive `lower_bound` to `upper_bound` range  either with the mouse or using `decrement_hotkey` and `increment_hotkey`; if `loop` is true, then `variable will wrap around (instead of being clamped) when hotkey'd outside of the range
* `gui_slider(name, variable, lower_bound, upper_bound, readout_in_degrees);` lets you scrub the real `variable` in the `lower_bound` to `upper_bound` range using the mouse; if `variable` is an angle in radians, you can pass true for `readout_in_degrees` in order to read it out in degrees
```c
bool paused = false;
real time = 0.0;
while (cow_begin_frame()) {
    gui_checkbox("paused", &paused, 'p');
    gui_readout("time", &time);
    if (gui_button("reset")) {
        time = 0.0;
    }

    if (!paused) {
        time += .0167;
    }
}
```
```c
real t = 0.0;
int map = 0;
while (cow_begin_frame()) {
    gui_slider("t", &t, 0.0, 1.0);
    gui_slider("map", &map, 0, 1, 'j', 'k', true);

    vec3 color = (map == 0) ? color_plasma(t) : color_rainbow_swirl(t);

    eso_begin(globals.Identity, SOUP_QUADS);
    eso_color(color);
    eso_vertex(-1, -1);
    eso_vertex(-1,  1);
    eso_vertex( 1,  1);
    eso_vertex( 1, -1);
    eso_end();
}

```

## 🔠 text
**basic billboarded text**; thank Sean Barrett for stb_easy_font.h!
```c
void text_draw(
        mat4 PV,
        char *text,
        vecX position_World,
        vecY color = { 1.0, 1.0, 1.0 },
        real font_size_in_pixels = 0,
        vec2 nudge_in_pixels = { 0.0, 0.0 },
        bool force_draw_on_top = false);
```
* `mat4 PV;` is the transform matrix
* `char *text;` is a NULL-terminated string
* `vecX *position_World;` is the (top left) position in world coordinates
* `vecY color;` is the color of the text
* `real font_size_in_pixels;` is the font size
* `vec2 nudge_in_pixels;` is how much the text will be nudged in screen coordinates
* `bool force_draw_on_top;` is whether you want to force the text to be drawn on top of everything else
```
text_draw(globals.NDC_from_Screen, "<- mouse", globals.mouse_position_Screen); 
```

## 🔴 recorder
**screen capture**; thanks Jon Olick for jo_mpeg.h!--and Wladislav Artsimovich for the C port :3

* press `?` for hotkey and tweaks
* captures are automatically saved to the recordings directory inside the codebase

## 🟧 window
**some little wrappers around GLFW**
```c
vec2 window_get_size();
void window_set_size(vec2 size);
void window_set_position(vec2 position);
void window_set_clear_color(real r, real g, real b, real a = 1.0);
void window_set_clear_color(vec3 rgb, real a = 1.0);
void window_set_floating(bool floating);
void window_set_decorated(bool decorated);
```
* the `size` of the window is in pixels
* the `position` of the window is in pixels
* the window is cleared to the (internally stored) clear color as part of `cow_begin_frame()`
* a "floating" window is always above any other windows
* a "decorated" window has a menu bar, quit button, etc.

## 💡 itri
**general-purpose shader for very basic drawing of indexed triangle meshes** (Phong shading or a single texture; can also do matcap)
* TODO

## 🐇 mesh
**just a couple convenient structs and some builtin meshes**
* TODO

## 🕶 shader
**easy to use shader wrappers (relatively speaking)**; if you want to do something avant garde, please read [learnopengl.com](learnopengl.com)

```c
Shader shader_create(
        char *vertex_shader_source,
        int num_vertex_attributes,
        char *fragment_shader_source,
        char *geometry_shader_source = NULL);
```
* returns a mysterious struct you need to hold onto and pass around
* each source should be a NULL-terminated string; supplying a geometry shader is optional
* `num_vertex_attributes` should be the number of `layout (location = i) in vecX foo;`-lines in `vertex_shader_source`


```c
void shader_set_uniform(Shader *shader, char *name, T value);
```
* specifies the `value` of uniform variable named `name` for the shader program corresponding to `shader_program_ID`
* the type `T` of `value` can be `bool`, `int`, `real`, `vec2`, `vec3`, or `mat4`
* the type must match (i.e. a `vec2` in your C++ code should correspond to a `vec2` in your GLSL code); the exceptition is a `real` in your C++ code should correspond to a `float` in your GLSL code

```c
void shader_pass_vertex_attribute(Shader *shader, int num_vertices, vecX *vertex_attribute);
```
* pass a `vertex_attribute` for all `num_vertices` vertices to the shader
* you need to pass attributes in the same order that they are laid out in your vertex shader (see sample code)
* the total number of times you call this function per-draw must match the `num_attributes` you supplied when you created the shader

```c
void shader_draw(Shader *shader, int num_triangles, int3 *triangle_indices) ;
```
* draw; hopefully something shows up 🙃
* `num_triangles` is the number of triangles in the indexed triangle mesh you are drawing
* `triangle_indices` is their indices.

```c
void eg_shader() {
    char *vertex_shader_source = R""(
        #version 330 core
        uniform mat4 transform;
        layout (location = 0) in vec3 vertex_position;
        layout (location = 1) in vec3 vertex_normal;
        out vec3 color;
        void main() {
            color = vertex_normal;
            gl_Position = transform * vec4(vertex_position, 1.0);
        }
    )"";

    char *fragment_shader_source = R""(
        #version 330 core
        in vec3 color;
        out vec4 fragColor;
        void main() {
            fragColor = vec4(color, 1.0);
        }
    )"";

    Shader shader = shader_create(vertex_shader_source, 2, fragment_shader_source);

    IndexedTriangleMesh3D mesh = meshlib.itri_bunny;
    int num_vertices       = mesh.num_vertices;
    vec3 *vertex_positions = mesh.vertex_positions;
    vec3 *vertex_normals   = mesh.vertex_normals;
    int num_triangles      = mesh.num_triangles;
    int3 *triangle_indices = mesh.triangle_indices;

    Camera3D camera = { 5.0 };
    while (cow_begin_frame()) {
        camera_move(&camera);
        shader_set_uniform(&shader, "transform", camera_get_PV(&camera));
        shader_pass_vertex_attribute(&shader, num_vertices, vertex_positions);
        shader_pass_vertex_attribute(&shader, num_vertices, vertex_normals);
        shader_draw(&shader, num_triangles, triangle_indices);
    }
}
```

 
## 🔊 sound
**sound and music**; thank Randy Gaul for cute_sound.h!
* does not work on Ubuntu 😔
* only supports 16-bit wav files
```c
void sound_attach_to_gui();
void sound_play_sound(char *filename);
void sound_loop_music(char *filename);
void sound_stop_all();
```
* `sound_attach_to_gui();` adds sound controls to the GUI
* `sound_play_sound(filename);` plays a sound once
* `sound_loop_music(filename);` loops a music track forever
* `sound_stop_all();` stops playing all sounds and music

# 🐌 snail.cpp
**smol and slow linalg library**
## FAQ
the snail types `vec2`, `vec3`, `vec4`, `mat2`, `mat3`, `mat4` are all plain old data structs (with some fancy pants operator overloading and things)

therefore, code like this
```c
vec2 a = { 1.0, 2.0 };
vec2 b = { 5.0, 3.0 } - a; // does NOT compile
```
will trigger compile error like this
```
error C2059: syntax error: '{'
error C2143: syntax error: missing ';' before...
```

the solution is to use a "constructor" if you are both creating and using a snail type on one line

i.e.
```c
vec2 a = { 1.0, 2.0 };
vec2 b = V2(5.0, 3.0) - a; // does compile :)
```

## accessors
the entries of a `vecX v` can be accessed in multiple ways                       
```c
v.x,  v.y,  v.y,  v.w                                                    
v[0], v[1], v[2], v[3]  
```                                                  
the entries of a `matX M` can be accessed like this
```c
M(row, column)
```
if you `#define SNAIL_I_SOLEMNLY_SWEAR_I_AM_UP_TO_NO_GOOD` you can also access like this                                        
```c
v.r,  v.g,  v.b,  v.a                                                    
v.xy                                                                      
v.xyz                                                                      
v.data[0], v.data[1], ...

M.data[0], M.data[1], ...
```


## "constructors"
typical
```c
vec2 V2(real x, real y);
vec3 V3(real x, real y, real z);
vec4 V4(real x, real y, real z, real w);
mat2 M2(real xx, real xy, real yx, real yy);
mat3 M3(...);
mat4 M4(...);
```
go up a dimension
```c
vec3 V3(Vec<2> xy, real z);
vec4 V4(Vec<3> xyz, real w);
```
all entries are the same
```c
vec2 V2(real s);
vec3 V3(real s);
vec4 V4(real s);
```
homogeneous transform 
```c
mat4 M4_Translation(real x, real y, real z = 0.0);
mat4 M4_Translation(vec2 xy);
mat4 M4_Translation(vec3 xyz);
mat4 M4_Scaling(real x, real y, real z = 1.0);
mat4 M4_Scaling(real s);
mat4 M4_Scaling(vec2 xy);
mat4 M4_Scaling(vec3 xyz);
mat4 M4_RotationAboutXAxis(real angle);
mat4 M4_RotationAboutYAxis(real angle);
mat4 M4_RotationAboutZAxis(real angle);
mat4 M4_RotationAxisAngle(vec3 axis, real angle);
```

## matrix-vector multiplication
$\mathbf{b} \leftarrow \mathbf{A} \mathbf{x}$
```c
mat3 A = ...;
vec3 x = ...;
vec3 b = A * x; // NOT the same as x * A
```
## solving a matrix-vector equation
solve $\mathbf{A} \mathbf{x} = \mathbf{b}$ for $\mathbf{x}$
* $\mathbf{x} \leftarrow \mathbf{A}^{-1} \mathbf{b}$
```c
mat3 A = ...;
vec3 b = ...;
vec3 x = inverse(A) * b;
```
## vector products
```c
real dot(vecX a, vecX b);
matX outer(vecX a, vecX b);
real cross(vec2 a, vec2 b); // "cross product"
vec3 cross(vec3 a, vec3 b); // actual cross product
```
* `dot(a, b)` returns $\mathbf{a} \cdot \mathbf{b}=\mathbf{a}^T \mathbf{b}$
* `outer(a, b)` returns $\mathbf{a} \mathbf{b}^T$
* `cross(a, b)` returns $\mathbf{a} \times \mathbf{b}^T$; for `vec2`'s assumes a $0$ $z$-component and returns the $z$-component of the result
## vector norm
```c
real squaredNorm(vecX a);
real norm(vecX a);
vecX normalized(vecX a);
```
* `norm(a)` returns $|\mathbf{a}|$, i.e. the length of $\mathbf{a}$
* `squaredNorm(a)` returns  $|\mathbf{a}|^2$
* `normalized(a)` returns $\hat{\mathbf{a}} = \mathbf{a} / |\mathbf{a}|$
## component-wise operations
```c
vecX cwiseAbs(vecX a);
vecX cwiseMin(vecX a, vecX b);
vecX cwiseMax(vecX a, vecX b);
vecX cwiseProduct(vecX a, vecX b);
```
## matrix functions
```c
matX inverse(matX M);
matX transpose(matX M);
real determinant(matX M);
```
## pretty printing
```c
pprint(vecX a);
pprint(matX M);
```

<details open>
<summary>README</summary>

```

//                                                                              
// WARNING_____________________________________________________________________ 
//                                                                              
// i expect strict-aliasing optimizations will break this                       

pprint(matX M);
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
// unfortunately, this code is NOT                                               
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
