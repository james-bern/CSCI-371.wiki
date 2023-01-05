<details>
<summary>functions and structs</summary>

<hr>### 

🍲 **soup_draw** draws "soup," i.e. triangle-soup, point-soup (point cloud), line-soup...? the possibilities are endless

```c
void soup_draw(
        mat4 PVM,
        int primitive,
        int num_vertices,
        vecX *vertex_positions,
        vecY *vertex_colors,
        vecY color_if_vertex_colors_is_NULL,
        real size_in_pixels = 0,
        bool force_draw_on_top = false);
```
* `mat4 PVM` is the transform matrix
* `int primitive` can be `SOUP_POINTS`, `SOUP_LINES`, `SOUP_LINE_STRIP`, `SOUP_LINE_LOOP`, `SOUP_TRIANGLES`, `SOUP_TRIANGLE_FAN`, `SOUP_TRIANGLE_STRIP`, `SOUP_TRIANGLE_MESH` `SOUP_QUADS`, `SOUP_QUAD_MESH`
* `int num_vertices` is the number of vertices supplied
* `vecX *vertex_positions` are the positions of those vertices
* `vecY *vertex_colors` are the colors of those vertices; pass NULL to draw all vertices the same color
* `vecY color_if_vertex_colors_is_NULL` is the color used for drawing if `vertex_colors` is NULL
* `real size_in_pixels` is the size of the primitive in pixels; ignored when drawing triangles and quads; pass 0 to use default size
* `bool force_draw_on_top` is whether you want to force the primitives to be drawn on top of everything else; unless you're making a gui, typically pass false

```c
vec2 foo[] = { { -1.5, -1.5 }, { -1.5, 1.5 }, { 1.5, 1.5 }, { 1.5, -1.5 } };
soup_draw(PV, SOUP_QUADS, 4, foo, NULL, monokai.red);
```
<hr>

🥫 **eso** is "easy soup." it's just a wrapper around soup_draw that makes it so you don't have to worry about memory allocation 
```c
void eso_begin(mat4 PVM, int primitive, real size_in_pixels = 0, bool force_draw_on_top = false);
void eso_color(...);
void eso_vertex(...);
void eso_end();
```

</details>
<details open>
<summary>README</summary>

```c
// < cow.h >                                                                    
//         \   ^__^                                                             
//          \  (..)\_______           a                                         
//             (oo)\       )\/      quick                                       
//                 ||----w |      and dirty                                     
// _______________ || __  || ___ app library __________________ james-bern 2023 
```

big ideas
 - you can draw anywhere anytime
 - when using cow as intended, the code flow is LINEAR
   (you never have to think about events/callbacks, whether state is out of date, etc.)
 - all objects are plain old data structs (and zero is typically initialization)
 - an "app" is a while loop

<hr>

here is a cow app without comments

```c
// ...
while (cow_begin_frame()) {
    // ...
}
```

and here is a cow app with comments

```c
// hi!--i'm an "app"
// code *here* (before the loop) runs only once, before we enter the loop; good place to...
// - allocate memory
// - precompute stuff that won't change during the app
while (cow_begin_frame()) {
    // hello!--now we're inside the loop
    // code *here* is run once per frame; good place to...
    // - update whatever you stored in memory
    // - draw and interact (including gui_*(...) and friends)
}
```

here is a minimal running example of a cow app without comments

```c
int main() {
    cow_init();
    cow_reset();
    while (cow_begin_frame()) {
        // ...
    }
}
```

and here is a minimal running example of a cow app with comments

```c
int main() {
    cow_init(); // call me once per main
    cow_reset(); // call me before each app
    while (cow_begin_frame()) { // cow_begin_frame()...
        ////////////////////////// - returns false iff the user wants to quit!
        ////////////////////////// - handles any input events that happened since last time it was called
        ////////////////////////// - displays whatever was drawn since last time it was called
        ////////////////////////// - populates cow with useful facts about the current frame, e.g.,
        ////////////////////////// -- was a particular key pressed since last frame?
        ////////////////////////// -- what transformation matrix maps us from Screen (pixel) -> NDC?
        // your code here! do stuff!--draw stuff!
    }
}
```

here is how we do multiple sequential apps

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
    cow_init();
    cow_reset();
    app_A();
    cow_reset();
    app_B();
}
```

and here is how we do multiple apps using a little macro magic (bonus: gives you the ability to go back to previous apps, main menu, etc.)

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
        APP(app_A); // careful with the macro syntax!; don't mix and match
        APP(app_B);
    }
}
```

for help while cow is running, just press ? on the keyboard (don't forget to hold shift)

good luck; have fun; make moovies -jim

<hr>

technical details
 - cameras use a right-handed coordinate system (point along their negative z)
 - face culling is disabled                                                   

</details>