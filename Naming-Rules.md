# Global

* Do not use big letter everywhere in compiled code.
* For separation word use underscore.
* Big letter is only for preprocesor.

***

# File name

**prefix:**

* first two char from folder name and curent folder

**suffix:**

* complete file sufix

### example:

```
path .\infrastructure\network\signals\in_ne_signals_signal_cpp.cpp
```

* in - infrastructure
* ne - network
* signals - signals (current file folder)
* signal - file name
* cpp - complete file suffix

***

# Variable name

**prefix:**

* p - pointer
* v - vector
* pv - vector of pointers
* d - #define
* m - #define macro
* e - enumerator
* g - global variable
* l - local modul variable
* f - local function variable (static)
* c - const variable
* lc - local constatnt variable

**suffix:**

* ui32 - uint32_t
* ui16 - uint16_t
* ui8 - uint8_t
* i32 - int32_t
* i16 - int16_t
* i8 - int8_t
* d - double
* f - float
* b - bit (bool)
* str - String (wxString)

### example 1:

```c++
vector<signal*> pv_network_signals_signal;
```

**prefix:**

* p - pointer on variable signal
* v - vector<>

**name:**

* network_signals - variable name

**suffix:**

* signal - full name of variable type

### example 2:

```c++
wxString file_path_str;
```

**name:**

file_path - variable name

**suffix:**

* str - shortcut name of variable type

### example 3:

```c++
void function (void)
{
static time_t *fp_data_time;
    return;
}
```

**prefix:**

* fp - function pointer on uint8_t

**name:**

* data - variable name

**suffix:**

* time - full name of variable type without suffix

***
