<details>
<summary>functions</summary>

</details>
<details open>
<summary>README</summary>

```c++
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

```c++
// ...
while (cow_begin_frame()) {
    // ...
}
```

and here is a cow app with comments

```c++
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

```c++
int main() {
    cow_init();
    cow_reset();
    while (cow_begin_frame()) {
        // ...
    }
}
```

and here is a minimal running example of a cow app with comments

```c++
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

```c++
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

```c++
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