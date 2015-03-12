### OYAJSon - ObsidianBlk's Yet Another JSon library
This is a simple C++11 library for creating, managing, and parsing JSon.

I wrote this so that I can include a very simple JSon system into my projects that I was intimately familiar with.

This library does not require any additional C++ libraries and should compile on Linux, Mac, and Windows systems.

_NOTE: Only tested on Linux so far._

### Compiling
A simple test program can be compiled using cmake or the Code::Blocks project included in the repo. Otherwise, it can be included in any project directly.

**WARNING:** This project includes a pre-compile script (*nix, Bash) that generates the file OYAJSon_version.cpp which contains the version number of the library. Compiling the library and test program with Code::Blocks or cmake re-generate this file.

_NOTE: For Windows users, compiling via mingw should work._

### Documentation
OYAJSon is fully documented, and can have documentation generated via Doxygen

### Usage
Below is an example of initializing a JSON Object with each of the supported JSon value types.

    OYAJSon::JSonValue v(OYAJSon::Object{
        {"num_val", 5},
        {"str_val", "this is a test string"},
        {"bool_val", true},
        {"null_val", nullptr},
        {"obj_val", OYAJSon::Object{
            {"Value1", 100},
            {"Value2", "String at depth 2"}
        }},
        {"arr_val", OYAJSon::Array{1, true, "String in Array"}}
    });

Following are also allowed...

    OYAJSon::JSonValue jv_num(5);
    OYAJSon::JSonValue jv_string("Hello World");
    OYAJSon::JSonValue jv_boolean(false);

__NOTE:__ The above is perfectly legal, however, calling ::to_str() or ::serialize() on any of the above three JSonValues will *NOT* result in a valid JSON string.

A valid JSON string is only generated when the JSonValue instance is a JSonType::JSonType_Object or JSonType::JSonType_Array