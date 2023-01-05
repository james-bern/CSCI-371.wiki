<details open>
<summary>README</summary>

```
// < cow.h >                                                                    
//         \   ^__^                                                             
//          \  (..)\_______           a                                         
//             (oo)\       )\/      quick                                       
//                 ||----w |      and dirty                                     
// _______________ || __  || ___ app library __________________ james-bern 2023 

// // big picture ideas
// - you can draw anywhere anytime
// - when using cow as intended, the code flow is LINEAR
//   (you never have to think about events/callbacks, whether state is out of date, etc.)
// - all objects are plain old data structs (and zero is typically initialization)

// // what is an "app"?

// a cow "app" is basically just a while loop

// here is an "app" without explanatory comments

#if 0
// ...
while (cow_begin_frame()) {
    // ...
}
#endif

// here is an "app" with comments

#if 0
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
#endif

// here is a minimal running example of cow without comments

#if 0
int main() {
    cow_init();
    cow_reset();
    while (cow_begin_frame()) {
        // ...
    }
}
#endif

// here is a minimal running example of cow with comments

#if 0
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
#endif

// while the above example is A OK, it is often nice to have multiple apps per main
// here we extend it to handle multiple sequential apps

#if 0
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
#endif

// that'll work just fine, though i recommend you use the following macro magic
// it gives you some extra doo-dads like the ability to go back to previous apps and a main menu
// also you no longer have to call cow_init() or cow_reset() which i think is nice :)

#if 0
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
#endif

// for help while cow is running, just press ? on the keyboard (don't forget to hold shift)

// technical details
// - cameras use a right-handed coordinate system (point along their negative z)
// - face culling is disabled                                                   

// good luck; have fun; make moovies -jim
```
</details>