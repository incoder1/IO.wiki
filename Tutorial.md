(Under development)
# About IO

IO is a Jupiter satellite (Jupiter Moon), and in the same time the abbreviation of Input/Output.
Library is designed to provide C++ universal input and output with well known industry standard data formats, like: text XML and JSON or binary ASN1 or Google Protocol buffers.

At the moment only XML is implemented. Another data-formats is under construction. 

IO is cross platform and cross compiler C++ 11+ run-time library. At the moment following configuration supported (tested):
Windows 7 and GCC [MSYS2](http://www.msys2.org/)/[MinGW64 MSYS2 distribution](https://mingw-w64.org/doku.php) 
Windows 10 and GCC [MSYS2](http://www.msys2.org/)/[MinGW64 distribution](https://mingw-w64.org/doku.php) 
Windows 7 and GCC [MSYS2](http://www.msys2.org/)/[MinGW64 TDM distribution](http://tdm-gcc.tdragon.net/) 
    

# Building and installing library

IO is a run-time library can be used as static or dynamic (DLL or shared) library. In order to use it, you need to build it first. There are several build options, which were explained in [README.md](https://github.com/incoder1/IO/blob/master/README.md) This section explains preconditions.

## Microsoft Windows with GCC (MinGW64) and MSYS2
Download and install [MSYS2](http://www.msys2.org/) if not yet. Install Gnu Compiler Collection (GCC) as described at  
[MSYS2 documentation](https://github.com/orlp/dev-on-windows/wiki/Installing-GCC--&-MSYS2).

Then install GNU lib-iconv and gnutls-devel packages using pacman, using following commands:

`pacman -S pack-config mingw-iconv gnutls-devel`

Now you can build library using GNU make or cmake like described in [README.md](https://github.com/incoder1/IO/blob/master/README.md)

## Microsoft Windows with Microsoft Visual C++ (Visual Studio)

To build library using Microsoft C++ compiler you need Visual Studio or Vistual Studio Build tools version 15 or newer with C++ compiler option installed. Building with nmake described at [README.md](https://github.com/incoder1/IO/blob/master/README.md). 
If you'd like to build with cmake, it is considered to use cmake-gui. 

## Linux/POSIX 
Make sure that you have installed following:
1. GCC with G++ packages, version 4.7 is minimal for C++ 11. It is recommended to use GCC 5 +
2. Development package of GNU TLS library, version 3.0 is minimal required version
3. Check pkg-config package installed

Now you can build with GNU make or CMake as described at [README.md](https://github.com/incoder1/IO/blob/master/README.md). 

# Byte buffer

Byte buffer is dynamic memory array container with uint8_t background data array. Unlike std::vector or another STL containers byte buffer designed especially for input and output operations.  

Difference from std::vector<uint8_t>
* Byte buffer is non copyable, but movable. E.g you if you need put a buffer a function parameter you should use reference or move reference;
* Unlike Vector byte buffer can not extend underlying dynamically allocated memory block. Memory allocation and reallocation is under your direct control; 
* Unlike any STL containers all byte buffer method never throws, including std::bad_alloc, and can be used when exceptions support is off by compiler options;  
* Byte buffer have no begin and end iterators. Position and last iterators exist instead. Position is set on the first byte where data can be pushed into, and the last shows on last pointer just after last buffer filled byte. 

Typical usage of byte_buffer:

`std::error_code ec;
 io::byte_buffer buff = io::byte_buffer::allocate(ec, 1024);
 io::check_error_code(ec);
 buff.put(123);
 buff.put("Hello world!");
 buff.put(123.456);
 buff.flip();
 out->write(ec, buff.position.get(), buffer.size() );
 io::check_error_code(ec);`

or

` std::error_code ec;
 io::byte_buffer buff = io::byte_buffer::allocate(ec, 1024);
 std::size_t read = in->read(ec, buff.position.get(), buff.capacity() );
 io::check_error_code(ec);
 buff.move(read);
 buff.flip();
 out->write(ec, buff.position.get(), buffer.size() );
 io::check_error_code(ec);`


# Generic Input and output interface
According Bjarne Stroustrup C++ do not have input and output operators, and it can be implemented by the language itself. With is means that input and output can be implemented by the library, as well as C++ standard library have input and output streams as the reference implementation. 
### What is wrong with the C++ standard library streams?
* Streams were designed for text data formats, i.e. to replace C printf family functions. Thay are not really comfortable for working with binary data. 
* Streams have some strange abstraction design. For instance streams depends on underlying stream buffer implementation, which is mean a data processing algorithm have a dependency on data obtaining algorithms. This may lead to a bad or over complicated software design. 
* Streams do not have comfortable error handling methods, e.g. it is exception model based mostly. 
* Streams have "close" method which may lead to unexpected issues in data processing application logic. For example closed stream object used for obtaining data. This is especially risky for multi-threading data processing algorithms.

### IO input output design principles
* A generic API  for input/output operations whenever data comes from or  should be put into
* Resource Acquisition Is Initialization (RAII)  - call to a constructor or factory method obtains input/output  resource when destructor call closes resource; 
* Input/Output errors is not an exceptional case and should be easily handled and processed;
* Call to any input or output method should be exceptions safe, i.e. should not throw (noexcept) and guaranty for not throwing;
* Should be an option to build input/output error handling i.e. use or not to use C++ exceptions;
* Textual input/output should be based on top of binary  API;
* C++ 11 language and standard library features like noexcept, movable semantic with perfect forwarding, as well as system error should be used were relevant;
* Smart pointers (smart references) rather than raw pointer on reference or scoped resource owning like foo(std::fostream&) for polymorphic class objects

### Implementation principles
* Compile twice run everywhere
* No side effects where possible, or guaranty for thread safety where no possibility to avoid side effects
* Constructors and destructor must not throw
* Reference implementation streams should use system operating system calls rather than C library, to avoid C library file buffers overheads;
* Performance does meter, but with compromise with the development effort
* As less external dependencies as possible, to avoid DLL hell


## Smart pointer with intrusive reference counting strategy 
C ++ Technical Report 1 introduces generic smart pointer library addition into C ++ standard library. Interfaces was moved from Boost smart pointer. However for intrusive reference counting strategy implemented over the make_shared/enable_shared_from_this instead of boost :: intrusive_ptr template. make_shared/enable_shared_from_this together with shared_ptr has the benefit of intrusive_ptr the - it is generic and can not be used with the legacy code without modifying it. And in the same time is uses 8 or 16 additional bytes peer each smart reference for 32 and 64 bit CPU architecture correspondingly. IO is new library, so it can save some memory using boost:intrusive_ptr. 

If you using boost in your project, you can define IO_HAS_BOOST macro and let IO build system know about boost (cmake will pick up it automatically if boost is available). Otherwise IO will use embedded intrusive_ptr extracted from boost.  
IO provides type definitions for smart references to avoid long type names like 
` boost::intrusive_ptr<io::read_channel> `
or multiple unreadable definitions like 
` auto rch = f.open_for_read(ec);`

Short names always have next pattern `s_[reference_type_name]` for example `s_read_channel`. 

IO also provides base class for simplify implementing reference on implementation with intrusive reference counting strategy called `io::object`.
 
If you implementing your own interface which is expected to be used with intrusive smart pointer you can use following technique:

` class my_operation: public io::object {
 public:
   constexpr my_operation() noexept:
    io::object()
 {}
 void foo() {}
 virtual ~my_operation() noexcept override;
 };
 …
 my_operation::~ my_operation()
 {}
 DECLARE_IPTR(my_operation);
 …
 s_my_operation op(new (std::nothrow) my_operation() );
 if(op)
    op->foo();`

## Channels
The channles.hpp header defines pure virtual classes (interfaces) with generic input output API.  
Core interfaces are read_channel and write_channel. This is synchronous low level binary input/output operations. There is read_write_channel for resources like TCP network sockets and random_access_channel interface for resources like a file.

## Files
## Network Sockets
### SSL and TLS security channels addition
### Unique Resource Identifier (URI) 
## Error handling
### unsafe wrapper template

# Console framework
## UNICODE input and output
### Windows console and UNICODE
## Alternative cin, cout and cerr
## Terminal colors support

# Text 
## Character sets and UNICODE
## Byte Order Mark (BOM) 
## Character sets and converting between different character sets 
## Non cryptographic string hashing
## Constant string
## Save memory with dynamic string pooling 

# XML
## XML Parsing with StAX XML pool API
### Reading XML into POCO classes or raw  C structures structures 
## Writing XML from POCO classes 
### Generating XSD schema from POCO  
